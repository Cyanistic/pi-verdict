# Fork decisions: classifier instructions and local development

This fork amends ADR-0009 and ADR-0001.

Native decisions precede chat fallback. A fallback cannot relax a demoted ask, so pass the same workflow notes to native classifiers in the question instructions, separate from transcript data. Project files stay chat-only. The audit digest covers only the context sent to that layer.

During extension development, automatic restoration can erase intentional edits. At extension load, explicit `protectExtension: false` omits the extension from the protected set used for both write checks and integrity snapshots. This lets an agent modify future gate code, so keep the default on outside trusted development. Configuration and audit paths remain in the set. Restart to change modes.
