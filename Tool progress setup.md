## Telegram: real-time tool progress + automatic cleanup — setup guide


A reusable, self-contained guide for making Hermes Agent show live tool-execution
progress in Telegram and delete those progress messages automatically once the
final answer is delivered — while keeping the final answer and other assistant
messages.

Written against a real installation:
Hermes Agent v1.1.0 (`2026.9.24`), git `064c0c9df2d1`, local git install
Python 3.14, gateway running as a systemd user service (`hermes-gateway.service`)
Config: `/home/openclaw/.hermes/config.yaml`
Paths, line numbers and key names in this guide are from that version. Hermes
changes internal layout between releases. Step 0 tells you how to confirm the
same things in your installation before changing anything. Do not skip it.

0. What you are building
During a task in Telegram:
A progress bubble is posted and edited in place as tools run, e.g.
`💻 Terminal …`, `🌐 Browser …`, `🐍 Python …`, `📄 File …`.
Long runs may also post/edit a `⏳ Working — N min` heartbeat.
When the final answer is delivered, the progress bubble and heartbeat are
deleted automatically.
The final answer, interim assistant messages, approvals and clarification
prompts are not deleted.
Requirements the feature depends on:
The platform must support editing messages (for in-place progress updates)
and deleting the bot's own messages (for cleanup). Telegram does.
The gateway must resolve a per-platform display setting for Telegram that is
not `off`.
The gateway must track the ids of the progress messages it sent and register a
post-delivery cleanup hook.
If any of those is missing in your install, see §6 (adaptation / fallback).
---
1. Before changing anything: inspect your own installation
Run these checks and record the answers. Every later step is conditional on them.
1.1 Version and config location
```bash
hermes --version
printenv HERMES_HOME            # empty means the default ~/.hermes
ls -l "${HERMES_HOME:-$HOME/.hermes}/config.yaml"
```
Note the version string and whether the config is the default one or a
profile-specific one (`$HERMES_HOME/profiles/<name>/config.yaml`). Apply changes
to the config of the gateway/profile that actually serves Telegram, not
necessarily the default profile.
1.2 Current effective settings (raw values)
```bash
hermes config get display.tool_progress
hermes config get display.platforms.telegram.tool_progress
hermes config get display.platforms.telegram.cleanup_progress
hermes config get display.platforms.telegram.busy_ack_detail
hermes config get streaming.enabled
hermes config get display.platforms.telegram.streaming
```
`Config key not set` is normal for keys that fall back to a default or a plugin
declared default. Record which of the Telegram keys are already set — an
existing value may be the reason nothing appears.
Also check for legacy/competing keys that can override behaviour:
```bash
grep -n "tool_progress_overrides" -A8 "${HERMES_HOME:-$HOME/.hermes}/config.yaml"
grep -n "^streaming:" -A6 "${HERMES_HOME:-$HOME/.hermes}/config.yaml"
```
`display.tool_progress_overrides` (legacy map) and the top-level
`display.tool_progress` are lower precedence than `display.platforms.telegram.*`
but higher than plugin defaults in the versions that support them. An unexpected
value there can defeat your change.
1.3 Is Telegram a plugin or core, and what does it declare by default?
In this version Telegram is an optional plugin at
`plugins/platforms/telegram/adapter.py`, and it registers a platform display
override that quiets progress on mobile:
```python
# plugins/platforms/telegram/adapter.py (near register(), ~line 6661 in v1.1.0)
display_tier="high",
# Mobile inbox: quiet tool_progress / busy-ack, but keep interim commentary and heartbeats.
display_overrides={"tool_progress": "off", "busy_ack_detail": False},
```
Discord, by contrast, declares only a reasoning-style override, so it inherits
the global `tool_progress: all`. That asymmetry is the root cause of
"progress on Discord, not Telegram".
Inspect your install:
```bash
# locate the Telegram adapter/plugin
grep -rln "display_overrides" --include=*.py . | grep -i telegram
grep -rn "tool_progress" --include=*.py <path-to-telegram-adapter> | head -20

# is there a per-platform cleanup mechanism at all?
grep -rn "cleanup_progress" gateway/ plugins/ | head -30
grep -rn "register_post_delivery_callback" gateway/ | head -20
grep -rn "_cleanup_msg_ids" gateway/ | head -20
```
What you are looking for:
`display_overrides` containing `tool_progress: off` for Telegram (the cause).
A cleanup implementation keyed on `cleanup_progress` (in v1.1.0:
`gateway/run_turn_bubble_cleanup.py`, `register_bubble_cleanup()`), and
`register_post_delivery_callback` on the base adapter.
`tool_progress_enabled` gating the progress queue in the turn runner
(in v1.1.0: `gateway/run_turn.py`, ~line 849):
```python
  tool_progress_enabled = progress_mode not in {"off", "log"} and not is_webhook and not bot_peer
  ```
When this is false, no progress queue is created and every tool event is
dropped before any adapter call. Enabling token streaming would not help —
the decision happens earlier.
If your install has none of these (much older version), see §6.
1.4 Adapter capabilities (needed for cleanup)
The cleanup hook requires the adapter to expose both:
`delete_message(chat_id, message_id) -> bool` (Telegram: delegates to the
Bot API `deleteMessage` through its flood-window helper; the Bot API allows
deleting bot messages within 48 hours, which is irrelevant for immediate
end-of-turn cleanup).
`register_post_delivery_callback(...)` (base adapter class in v1.1.0).
Check:
```bash
grep -n "async def delete_message" <path-to-telegram-adapter>
grep -n "def register_post_delivery_callback" gateway/platforms/base.py
```
If either is missing, cleanup cannot run safely — see §6.3.
1.5 Streaming state (important for not deleting the answer)
Check whether token streaming is enabled for Telegram:
```bash
hermes config get streaming.enabled
hermes config get display.platforms.telegram.streaming
```
## Note the key paths: 

gateway token streaming is the top-level `streaming.enabled`
(`display.streaming` is CLI-only in this version and does not control the
messaging gateway). A per-platform `streaming` override, if present, wins for
that platform.
With streaming off (the usual default), the final answer is sent as a new
message, separate from the progress bubble, so deleting the bubble cannot
delete the answer. With native/streaming modes the final frame can be the same
message as the progress lines overlaid in it — then deleting that message would
delete the answer. If you enable streaming later, see §6.4 before doing so.

2. Configuration
2.1 Back up first
```bash
cp "${HERMES_HOME:-$HOME/.hermes}/config.yaml" \
   "${HERMES_HOME:-$HOME/.hermes}/config.yaml.bak.$(date +%Y%m%d%H%M%S)"
```
2.2 Apply the settings (supported command, not a hand edit)
Use the CLI so YAML quoting/nesting stays valid:
```bash
hermes config set display.platforms.telegram.tool_progress all
hermes config set display.platforms.telegram.busy_ack_detail true
hermes config set display.platforms.telegram.cleanup_progress true
```
Why these values:
`tool_progress: all` — show every tool call with a short preview (same level
as Discord's global default). Other values: `new` (only when the tool changes,
quieter), `verbose` (full args/results, noisier), `off` (silent), `log`
(silent in chat, appends to `~/.hermes/logs/tool_calls.log`, gateway-only).
`all` is the right choice for the "show everything" requirement.
`busy_ack_detail: true` — include iteration/activity detail in busy
acknowledgements and heartbeats, matching Discord's default. Cosmetic; drop
it if you prefer terse mobile acks.
`cleanup_progress: true` — delete the turn's tracked progress/status bubbles
after a successful final delivery.
Resulting YAML (equivalent; prefer `hermes config set`):
```yaml
display:
  platforms:
    telegram:
      tool_progress: all
      busy_ack_detail: true
      cleanup_progress: true
```
Nesting rules that bite people:
The canonical prefix is `display.platforms.<platform>.<key>`.
Top-level `platforms.<name>` is connection config (`enabled`, token,
home channel, etc.), not display. Do not put these keys there.
The shorthand `hermes config set platforms.telegram.tool_progress all` is
redirected to the canonical key in recent versions, but use the canonical
form to be explicit.
Values are per-platform. Setting `display.tool_progress: all` globally would
also change Discord/Slack/etc.; only use that if you actually want that.
2.3 Does the gateway need a restart?
In v1.1.0 the gateway loads its config fresh per turn, so no restart is needed
and the next turn picks the change up. If your version caches config at
startup, restart while idle (a restart interrupts any in-flight turn):
```bash
hermes gateway status
hermes gateway restart      # only if your version does not pick up config live
```
Do not restart mid-task; and if the gateway is managed by systemd/launchd, use
the service command your install provides rather than killing the process.
2.4 Profiles / multiple gateways
If Telegram is served by a non-default profile or a separate gateway instance,
set the keys in that instance's config (and, if the platform is a plugin loaded
from a package, remember the plugin default still applies — the operator
override wins, but only in that config).
---
3. Verification
3.1 Config is stored and resolved
```bash
hermes config get display.platforms.telegram.tool_progress        # all
hermes config get display.platforms.telegram.cleanup_progress     # true
hermes config get display.platforms.telegram.busy_ack_detail       # true
```
Optional: resolve through the gateway's own resolver. Run this with the same
Python interpreter the gateway uses (find it from the service definition or
`ps` for the gateway process), from the Hermes source root:
```bash
python3 - <<'PY'
import sys
sys.path.insert(0, "/path/to/hermes-agent")   # or the installed package root
from gateway.run import _load_gateway_config
from gateway.display_config import resolve_display_setting
cfg = _load_gateway_config()
for k in ("tool_progress", "cleanup_progress", "busy_ack_detail"):
    print("telegram", k, "=", resolve_display_setting(cfg, "telegram", k))
print("discord tool_progress =", resolve_display_setting(cfg, "discord", "tool_progress"))
PY
```
Expected: `telegram tool_progress = all`, `telegram cleanup_progress = True`,
and Discord unchanged (`tool_progress = all`, `cleanup_progress = False`).
Module paths differ between versions — if the imports fail, use §1.2/§1.3 and
the live test below instead; the live test is the authoritative check.
3.2 Live test (the real proof)
Send the Telegram bot a task that uses at least three different tools, e.g.:
> Run `date`, fetch a URL with the browser tool, and run a short Python snippet
> that prints the current time. Then summarize what you did.
Expected sequence in the chat:
A progress bubble appears with the first tool line and edits in place
as more tools run (you may see several tool lines in one bubble).
For a long task, a `⏳ Working — N min` heartbeat may appear/edit.
When the final answer is delivered, the progress bubble and heartbeat
disappear.
The final answer is still there, readable.
Then check the gateway log for cleanup problems (absence of errors plus the
messages disappearing is the success signal):
```bash
grep -i "Temp bubble cleanup\|Failed to delete Telegram\|Progress message error" \
  "${HERMES_HOME:-$HOME/.hermes}/logs/gateway.log" | tail -20
```
The cleanup logs a line only when deletes fail
(`Temp bubble cleanup for session <key>: N of M deletes failed`).
Negative checks (confirm the boundaries):
Failing task: ask for something that fails (e.g. run a command that exits
non-zero and report it). Bubbles are intentionally kept as breadcrumbs on
failed/interrupted runs; the error answer remains.
Queued follow-up: while a task is running, send a second message. The
first turn's bubbles should be deleted before the second turn starts.
Long task: confirm the heartbeat is removed with the bubble.
3.3 Source-tree regression tests (if your install has them)
This feature has dedicated tests in
`tests/gateway/test_run_cleanup_progress.py` (normal cleanup, callback
chaining, queued follow-up, in-flight send at handoff, one slow delete, hung
sender, cancel). Run them with an isolated `HOME`/`HERMES_HOME` — the test
suite refuses file I/O against the real Hermes home
(`tests/home_io_guard.py`).
```bash
# install pytest into a temp target so the runtime venv is untouched
uv pip install --python <gateway-python> --target /tmp/pt pytest pytest-asyncio

HOME=/tmp/fakehome HERMES_HOME=/tmp/hermes_test_home \
PYTHONPATH=/tmp/pt \
  <gateway-python> -m pytest tests/gateway/test_run_cleanup_progress.py \
  -q -p no:cacheprovider
```
Expected: all passed. Without the isolated `HOME`/`HERMES_HOME` you will see
`TEST BUG: file I/O against the REAL hermes home` — that is the test guard,
not a code failure.
If pytest is unavailable and you cannot install it, the live test in §3.2 is
sufficient; the source tests are a stronger regression net, not a prerequisite.
3.4 Extra regression test for the real adapter (recommended)
The suite above uses a fake adapter that records deletes. To exercise the real
`TelegramAdapter.delete_message` path (Bot API `deleteMessage` through the flood
window), add a test that constructs the real adapter with a stub bot and fires
the cleanup callback. Sketch:
```python
import asyncio
from types import SimpleNamespace
from unittest.mock import AsyncMock, MagicMock

from gateway.config import PlatformConfig
from gateway.run_turn_bubble_cleanup import register_bubble_cleanup
from gateway.session import SessionSource
from plugins.platforms.telegram.adapter import TelegramAdapter


def _adapter():
    a = TelegramAdapter(PlatformConfig(enabled=True, token="***"))
    a._bot = MagicMock()
    a._bot.delete_message = AsyncMock(return_value=True)
    return a


def _ctx(adapter, progress_ids, final_id):
    return SimpleNamespace(
        _cleanup_progress=True,
        _cleanup_adapter=adapter,
        _cleanup_msg_ids=list(progress_ids),
        session_key="agent:main:telegram:dm:8005286054",
        run_generation=None,
        source=SessionSource(platform="telegram", chat_id="8005286054"),
    )


def test_deletes_progress_keeps_final():
    async def main():
        a = _adapter()
        ctx = _ctx(a, ["111", "222"], "999")
        register_bubble_cleanup({"final_response": "done"}, ctx)
        cb = a.pop_post_delivery_callback(ctx.session_key)
        assert callable(cb)
        await cb()
        deleted = {c.kwargs["message_id"] for c in a._bot.delete_message.await_args_list}
        assert deleted == {111, 222}
        assert 999 not in deleted          # final answer untouched

    asyncio.run(main())


def test_failed_run_skips_cleanup():
    async def main():
        a = _adapter()
        ctx = _ctx(a, ["111"], "999")
        register_bubble_cleanup({"failed": True, "error": "boom"}, ctx)
        assert a.pop_post_delivery_callback(ctx.session_key) is None
        assert not a._bot.delete_message.await_args_list

    asyncio.run(main())


def test_one_failed_delete_does_not_block_others():
    async def main():
        a = _adapter()
        a._bot.delete_message = AsyncMock(side_effect=[Exception("boom"), True])
        ctx = _ctx(a, ["111", "222"], "999")
        register_bubble_cleanup({}, ctx)
        cb = a.pop_post_delivery_callback(ctx.session_key)
        await cb()                            # must not raise
        assert a._bot.delete_message.await_count == 2

    asyncio.run(main())
```
Run it with the same isolated `HOME`/`HERMES_HOME` and `PYTHONPATH` as §3.3.
Adjust imports/module paths to your version. This is the test that proves the
deletion uses the real adapter path and never targets the final answer id.
---
4. What the implementation actually does (reference)
Useful when debugging or porting to another version.
Resolution. Per-platform display settings resolve in this order:
`display.platforms.<platform>.<key>` → `display.<key>` → the platform's
registered defaults (its `display_tier` + `display_overrides`) → global
defaults. Telegram's plugin registers `tool_progress: off`; Discord registers
no such override, so it uses the global `all`. (`gateway/display_config.py`.)
Gate. The turn runner resolves the mode and sets
`tool_progress_enabled = mode not in {"off","log"} and not webhook and not bot_peer`.
When false, `needs_progress_queue` is false, no queue exists, and tool
events are dropped (`gateway/run_turn.py`). This is why enabling token
streaming does not produce progress.
Emission. With progress enabled, tool start/complete events render into
one editable bubble per chat (accumulate mode), throttled to ~1.5 s between
edits (`gateway/run_turn_progress.py`, `send_progress_messages`). Status
messages and heartbeats go through the same queue.
Tracking. Every successfully sent progress/status message id is appended
to the turn context's cleanup list (`_cleanup_msg_ids`). Heartbeat ids are
appended too. Interim assistant messages and the final answer are not.
Cleanup. After the final response is delivered successfully, a
post-delivery callback deletes the tracked ids
(`register_bubble_cleanup`, `gateway/run_turn_bubble_cleanup.py`), bounded
per delete and tolerant of individual failures. It is registered on both the
normal final-delivery path and the queued-follow-up path. Runs flagged
`failed` skip cleanup.
Guard rails. Only tracked bot messages are deleted, so user messages,
other bots' messages, the final answer and assistant narration cannot be
removed by this mechanism.
Known limitation: if the final answer shares the progress message id (native
streaming modes that overlay progress in the same frame), cleanup would delete
the answer too. Keep token streaming off for Telegram, or extend the cleanup
to exclude the final message id before enabling it.
---
5. Troubleshooting
Symptom	Likely cause	Check	Fix
No progress bubble at all	Effective Telegram `tool_progress` is `off` (plugin default, per-platform override, legacy map, or global `off`)	§1.2/§1.3; effective resolution; live task	Set `display.platforms.telegram.tool_progress: all`; remove conflicting legacy/global values; confirm the gateway serves this config
Bubbles appear but never update	Adapter cannot edit (would normally send separate messages), flood control, split/oversized messages, tool emits no start/complete	Logs for `Progress message error`, flood/429 messages; try a short terminal command	Check adapter `edit_message`; consider `tool_progress: new`; wait out flood windows
Bubbles stay after the answer	`cleanup_progress` not true for Telegram, run flagged failed/interrupted, adapter lacks `delete_message`/`register_post_delivery_callback`, delete failures	`hermes config get ...cleanup_progress`; logs for `Temp bubble cleanup ... deletes failed` and `Failed to delete Telegram message`; confirm the run completed (not failed/cancelled)	Set the key; for failed runs decide whether to change the guard (§6.2); fix delete errors (permissions/flood/48 h)
Final answer disappeared	Final answer shares the progress message id (native/streaming mode) or an id-tracking bug	Streaming setting; whether the answer and bubble were the same message	Keep streaming off; if streaming is required, implement final-id exclusion before enabling
Change not applied	Wrong config/profile, wrong nesting (`platforms.telegram` vs `display.platforms.telegram`), invalid value ignored, version caches config, env override	`hermes config get` for the exact key; check `HERMES_TOOL_PROGRESS_MODE`; restart when idle if needed	Use canonical keys; set the profile/gateway that serves Telegram; restart idle; clear conflicting env
Tests fail with `TEST BUG: file I/O against the REAL hermes home`	Test guard blocks the real home	Run with isolated `HOME`/`HERMES_HOME` (§3.3)	Use temp `HOME`/`HERMES_HOME` and a temp pytest target
Deletion only partial	One delete failed (already deleted, flood, transient API error)	Cleanup log line reports `N of M deletes failed`	Re-run/delete manually if needed; failures are logged and non-fatal by design
Other notes:
Unsupported values are ignored with a warning rather than failing loudly in
some versions — always confirm the resolved value, not just that `config set`
returned success.
Progress is per chat/chat type. In groups/channels, visibility and deletion
rights depend on the bot's permissions; test in the actual chat type you use.
If the bot cannot delete its own messages in a given chat, cleanup cannot
work there even with the config on.
---
6. Adapting to other Hermes versions and layouts
6.1 First, identify what you have
```bash
hermes --version
grep -rn "cleanup_progress" gateway/ plugins/ 2>/dev/null | head
grep -rn "display_overrides" --include=*.py . | grep -i telegram
grep -rn "tool_progress_enabled" gateway/ | head
```
## Interpretation:

`cleanup_progress` + `register_post_delivery_callback` + `_cleanup_msg_ids`
exist → this guide's §2/§3 apply directly (per-platform key, tracking,
post-delivery hook).
Tool-progress override exists but no cleanup mechanism → you can get real
time progress (§2), but not automatic deletion. Use §6.2 or upgrade.
Neither exists (old version) → upgrade Hermes to a release that contains
the per-platform progress/cleanup implementation, or implement §6.3 manually.
Do not assume the keys exist just because they appear in recent docs.
6.2 Older versions without `cleanup_progress`
Options, in order of preference:
Upgrade Hermes to a version with the per-platform progress/cleanup
support, then re-run §0/§1 on the new version (paths and keys can move).
If only progress is needed, set `tool_progress: all` and accept leftover
bubbles (manual deletion). Not the same requirement.
Implement deletion as a plugin (§6.3), only if your version exposes a
post-final-delivery hook or a reliable place to run code after the answer.
6.3 If your version has no cleanup hook (manual/plugin implementation)
Requirements: identify progress messages vs the final answer, and delete the
former after the final send.
Algorithm:
Wrap/replace the adapter's progress send path so every successful progress
send records `(chat_id, message_id)` for the current session/run. Prefer a
hook the gateway already provides (post-delivery callback, session run
lifecycle, or an outbound-send wrapper scoped to the run) over polling.
On successful final delivery for that run, delete the recorded ids with the
platform's delete call (Telegram: `deleteMessage` via the adapter's
`delete_message`, flood-aware).
Never record or delete the final answer id; if your architecture cannot
distinguish them, do not enable auto-delete — a wrong deletion is worse than
clutter.
Handle failures individually (log, continue), cap total work, and skip
cleanup for failed/interrupted runs unless you deliberately want otherwise.
Caveats: without a post-delivery hook you may fire before the user sees the
answer or double-delete on retries; verify with the §3.2 live test and the
§3.4 adapter test before relying on it. If the platform cannot delete bot
messages at all, auto-cleanup is not achievable — fall back to a quieter
`tool_progress` mode (`new`) or a different platform.
6.4 If you enable live token streaming
Streaming can make the final frame the same message as the progress overlay.
Before enabling it for Telegram:
Confirm whether the final answer shares the progress message id, and
either exclude the final id from the cleanup set (code change), or
keep cleanup disabled for streaming modes.
Do not enable streaming and assume cleanup still deletes only the bubble.
6.5 Other platforms / layouts
The same per-platform keys work for any platform that supports edit+delete;
the Telegram-specific parts are the plugin's default override and the Bot API
delete/flood behavior. Apply `display.platforms.<platform>.*` for that
platform and verify with a live task there.
If the platform is core rather than a plugin, the `display_overrides` may live
elsewhere; search for the setting rather than the file path.
If your install uses multiple profiles/gateways, apply to the one serving the
chat and re-check §1.1.
If the gateway is run in Docker/WSL/container, config edits and restarts must
happen in the environment that runs the gateway, not just on the host.

7. Rollback
```bash
hermes config set display.platforms.telegram.cleanup_progress false
hermes config set display.platforms.telegram.tool_progress off      # optional: return to quiet default
hermes config set display.platforms.telegram.busy_ack_detail false  # optional
```
Or restore the backup from §2.1. Progress bubbles already delivered are not
retroactively deleted by rolling back; cleanup applies to subsequent turns.
---
Appendix: quick command sheet
```bash
# inspect
hermes --version
hermes config get display.platforms.telegram.tool_progress
hermes config get display.platforms.telegram.cleanup_progress
hermes config get display.platforms.telegram.busy_ack_detail

# apply
hermes config set display.platforms.telegram.tool_progress all
hermes config set display.platforms.telegram.busy_ack_detail true
hermes config set display.platforms.telegram.cleanup_progress true

# verify live: run a multi-tool task in Telegram, confirm bubble appears/updates
# and disappears after the final answer, then:
grep -i "Temp bubble cleanup\|Failed to delete Telegram" \
  "${HERMES_HOME:-$HOME/.hermes}/logs/gateway.log" | tail -20

# rollback
hermes config set display.platforms.telegram.cleanup_progress false
```
Environment note for this guide's author: Hermes v1.1.0, git `064c0c9df2d1`,
config `/home/openclaw/.hermes/config.yaml`, gateway systemd user service.
Verification results there: 7/7 cleanup tests in
`tests/gateway/test_run_cleanup_progress.py` and 3/3 real-adapter cleanup tests
passing, with `telegram tool_progress=all`, `cleanup_progress=true`,
`busy_ack_detail=true` resolved and Discord unchanged.
