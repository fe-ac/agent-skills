# Personal Agent Skills

Arthur Cao's skills for email, structural plan review, travel planning, and Uptown Place HOA board meetings. Each folder under `skills/` contains the instructions for one workflow.

## Catalog

| Skill | Use it to |
| --- | --- |
| [email-style](skills/email-style/SKILL.md) | Draft or revise an email in Arthur's voice, ready to copy from chat. |
| [hcai-peer-review-comments](skills/hcai-peer-review-comments/SKILL.md) | Turn structural review notes into individual HCAI plan-review comments with citations verified against the governing California Building Code edition. |
| [travel-preferences](skills/travel-preferences/SKILL.md) | Apply Arthur's preferences when planning a trip, revising a family itinerary, choosing transportation, or making a packing list. |
| [uptown-place-board-meetings](skills/uptown-place-board-meetings/SKILL.md) | Prepare a working note from board correspondence, financial statements, and the meeting packet. Identify pending decisions, work status, and evidence for invoice approval. |

## Using a skill

Copy the complete `skills/<skill-name>/` folder into the skills directory used by your agent. For a project that loads skills from `.agents/skills/`, the email skill's instructions should land at `.agents/skills/email-style/SKILL.md`. Include the `agents/` folder when present.

Invoke the skill by name and supply the material it needs. For example, enter `Use $email-style to turn the notes below into a short reply to the project manager.` Then paste the notes.

For Uptown Place board preparation, also make the FE repository's `meeting-notes`, `vault-editing-style`, `obsidian-markdown`, and `ace-note-system` skills available in the same environment. They govern where the meeting note goes and how it is formatted.
