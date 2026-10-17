# Using lsltest

`lsltest` runs an LSL script outside Second Life: a Python interpreter with the language's semantics and a fake simulator that captures what the script does, so that a test (or an assistant) can assert on it. Standard library only, same package as `lslcheck`.

Words: the **grid** is Second Life; the **simulator** is the fake one lsltest runs the script in.

## A test

```python
from lsltest import LslTestCase

class DoorTest(LslTestCase):
    def test_owner_opens_and_timer_closes(self):
        script = self.load("door.lsl")        # attaches the script to a default object
        self.sim.start()                      # runs state_entry
        self.sim.touch()                      # touch_start, touch, touch_end by the owner
        self.assertGlobal(script, "gOpen", 1)
        self.sim.tick(9.0)                    # the clock moves, timers fire
        self.assertGlobal(script, "gOpen", 0)
        self.assertNoErrors()
```

Run with `python -m lsltest tests/` (or `lsltest tests/` once installed). `lsltest script.lsl` with no test does a smoke run: state_entry, one touch, then it prints the state, the chat, dialogs, textboxes, link messages, HTTP requests, emails, recorded calls and errors. Exit codes: 0 green, 1 a failed test or a script error, 2 a missing path or a script that does not parse.

Every method that injects an event or moves the clock runs the queued events before it returns, so an assertion right after it sees the result.

## What you can drive

`sim.start()`, `sim.touch(avatar)`, `sim.collision(avatar)`, `sim.say(avatar, channel, text)`, `sim.dialog_reply(avatar, button)`, `sim.textbox_reply(avatar, text)`, `sim.tick(seconds)`, `sim.changed(flags)`, `sim.on_rez(start_param)`, `sim.attach(avatar)` / `sim.detach()`, `sim.link_message(num, text, id, sender=0)`, `sim.money(avatar, amount)`, `sim.reset(script)`, `sim.http_respond(status, body)`, `sim.http_handler = lambda request: (200, body)`, `sim.http_in_request(url, method, body)`, `sim.notecard(name, text, cached=False)`, `sim.permission_policy`, `sim.avatar(name, group=...)`, `sim.rez(name, desc, owner, group)`. `sim.owner` is the owner avatar, `sim.objects[0]` the default object, `sim.constants["CHANGED_INVENTORY"]` any LSL constant.

## What you can assert

`assertSaid(text, channel=0)` / `assertNotSaid` (script chat on a channel, never what the test said itself), `assertOwnerSaid` / `assertNotOwnerSaid`, `assertSaidTo(avatar, text)`, `assertDialog(buttons=, contains=)`, `assertNoDialog()`, `assertListening(channel)`, `assertNoListens()`, `assertHttpOut(url_contains=, method=)`, `assertNoHttpOut()`, `assertLinkMessage(num=)`, `assertCalled("llSetColor", args...)` for builtins the simulator only records, `assertNotCalled`, `assertState(script, "name")`, `assertGlobal(script, "name", value)`, `assertNoErrors()`, `assertError("Math Error", script)`. Every text assertion takes `exact=True`. The raw records are on the simulator: `sim.chat`, `sim.dialogs`, `sim.http_out`, `sim.link_messages`, `sim.emails`, `sim.calls`, `sim.errors`.

## What the simulator enforces, like the grid

Strict types and implicit conversions, both operands of `&&` and `||` run (right one first), an integer mixed with a float goes through single precision, integer division truncates, `/` and `%` by zero kill the script with "Math Error", 32-bit integer wrap, 64 queued events then silent drops, 65 listens then "Too Many Listens", about 64 KiB of memory for code, globals and the locals of the running function then "Stack-Heap Collision", `llDialog` mistakes shouted on DEBUG_CHANNEL, chat cut at 1024 bytes, HTTP response bodies cut at HTTP_BODY_MAXLENGTH (2048 by default) with `HTTP_BODY_TRUNCATED` in the metadata, 25 `llHTTPRequest` per 20 seconds then `NULL_KEY`, a Content-Type custom header is a run-time error, `http_response` and `dataserver` reach every script of the prim, permissions arrive with `run_time_permissions`, `llGetNotecardLineSync` answers NAK until the notecard was read asynchronously, HTTP-in URLs die on rez and region restart, link messages delivered by prim, sensors nearest first (32 at most), linkset data at 128 KiB, forced delays move the clock, timers shorter than a frame are rounded up, a state change releases listens but not the timer, a value returned from an event handler is an error, rotations compose in LSL order.

lsltest's own guards, not grid limits: a call depth of 150, a string or list over 65536 items, two million statements or 20 seconds in one handler (`sim.max_statements`, `sim.max_handler_seconds`), 100000 records of one kind, 10000 rounds of scripts posting to each other in one `run()`, 100000 timer steps in one `tick()`, 120 nested expressions or blocks in the parser. The first five kill the script with a `ScriptError`, the `run()` and `tick()` guards raise `RuntimeError`, the nesting guard is a syntax error. Error messages name the script line.

## What it does not model

Physics, movement, chat range, rendering, region crossings, avatar animations beyond recording the call, prim parameters (recorded), sensors beyond distance, money beyond the event, memory beyond a rough count. A builtin it does not model is recorded with its arguments and returns the type's default value; `strict = True` on the test class raises instead, when a test must not pass by accident.

The complete reference is section 1b of [`skills/lsl-dev/references/testing.md`](https://github.com/MrWENS69/DARK_LSL_AI_LLM/blob/master/skills/lsl-dev/references/testing.md); every template of the skill ships with its tests in [`skills/lsl-dev/templates/tests/`](https://github.com/MrWENS69/DARK_LSL_AI_LLM/tree/master/skills/lsl-dev/templates/tests).
