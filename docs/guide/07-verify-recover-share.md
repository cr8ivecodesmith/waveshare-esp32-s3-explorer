# 07 — Verify, recover, and share

**Outcome:** You can tell the difference between a convincing explanation and observed behavior, recover from common setbacks, and carry what you learned into another project.

You don't need a polished result. A failed upload with a useful diagnosis, a funny screen animation, or a reliable tiny app can all teach you something.

## What can you actually claim?

Use the level of evidence you've gathered:

| Evidence | What it tells you |
| --- | --- |
| Agent proposed a change | There is a plan, not necessarily a working program |
| Source file changed | Code has changed; it may still be wrong |
| Arduino compile succeeded | The selected toolchain accepted the sketch |
| Firmware upload succeeded | The flashing tool reported success |
| Device behaved as expected | You observed working behavior on physical hardware |

A good question for your assistant:

> Summarize what we intended, which files changed, which checks actually ran, what I observed on the hardware, and what remains unverified. Do not claim the device worked unless I told you what I saw.

This is useful far beyond embedded projects.

## When something stops working

Start with evidence. Avoid changing five settings at once. Ask which *layer* appears broken:

1. **Can't compile?** Check toolchain and library versions; inspect the first meaningful error.
2. **Can't connect?** Check USB data cable, port, permissions, and the BOOT procedure.
3. **Upload completed but screen is blank?** Check the exact model, sketch and display setup; see whether a reset or power cycle is needed.
4. **Want the original apps back?** Use the firmware image and recovery procedure for the *touch* model from Waveshare.

Keep the [troubleshooting and recovery reference](../reference/troubleshooting-and-recovery.md) handy. Factory recovery is a deliberate flashing operation; don't erase flash impulsively.

If you have a Git workspace, inspect `git status` and `git diff` before asking the agent to undo anything. Discarding uncommitted edits can destroy work. Ask for a preview of any recovery command.

## Leave yourself a breadcrumb

A brief personal note is enough:

- **I tried:** the change or experiment
- **I observed:** what happened on the device
- **I learned:** one useful explanation or corrected assumption
- **I'd try next:** one possible follow-up

You can keep this privately, or share a short demo, screenshot, error story, or source link with others if you feel like it. Participation and sharing are optional.

**Final checkpoint:** You have a repeatable process—explore, form an expectation, change something, observe, and revise. That matters more than any specific example.

If you're curious, choose another [project idea](../project-ideas.md) and begin again.
