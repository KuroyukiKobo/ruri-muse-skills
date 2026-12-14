---
name: app-creation-space-ui-verification
description: Verify a Space UI fix on the user's device; treat it as unconfirmed until seen there.
---

# Verify a Space UI fix on the user's device

## Confirm the fix where the user sees it

- Treat a Muse artifact or Space layout fix as unconfirmed until you see it on the user's device.

- Announce the change as changed and awaiting the user's check, never as fixed, when you have only a code change or a test environment result.

- Check the bottom dock, the input field, the safe area, and any edge the host app can cover with extra care, because those are the places host chrome hides content.

- Treat a passing test as insufficient proof when the test environment cannot reproduce the host bottom icon bar.

- Ask the user for a screenshot or a direct check when you cannot reproduce their device, and read that screenshot before you claim the fix works.

- Name what a new screenshot still shows when the problem remains, and fix that exact overlap instead of repeating the same change.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to test the exact reported gesture, such as tapping the input field, rather than asking whether the screen looks right in general.
