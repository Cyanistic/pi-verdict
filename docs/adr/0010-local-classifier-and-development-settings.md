# Fork decisions: classifier instructions and local development

This fork amends ADR-0009 and ADR-0001.

Native decisions precede chat fallback. A fallback cannot relax a demoted ask, so pass the same workflow notes to native classifiers in the question instructions, separate from transcript data. Project files stay chat-only. The audit digest covers only the context sent to that layer.

## Shared classifier policy

A user can change how both models decide without editing the extension. Resolve each override from the protected user config only. Project files and transcripts never supply policy. Share verdict descriptions across protocols but keep each protocol's framing, response format and default wording. Workflow notes remain evidence of intent rather than a way to override criteria.

Fingerprint the rendered instructions and background separately for each layer. This distinguishes policy revisions in audit data without recording the policy text. This replaces the earlier context-only digest.

## Local development

During extension development, automatic restoration can erase intentional edits. At extension load, explicit `protectExtension: false` omits the extension from the protected set used for both write checks and integrity snapshots. This lets an agent modify future gate code, so keep the default on outside trusted development. Configuration and audit paths remain in the set. Restart to change modes.
