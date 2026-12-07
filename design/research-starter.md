# Research project starter design

Status: working scaffold proposal v0.3, 2026-12-07. Copyable [starter files](../starter/README.md) are available; not a deployed GitHub template repository.

## What a starter should make easy

Anyone should be able to start a research project with a few intelligible files. A project may investigate a broad region or one narrow question. It may have a single participant indefinitely. Its governance, methods and language are locally chosen. Forking and combining should preserve source context, attribution, evidence limits and disagreements without imposing a common research ontology.

Expect each OAR project to maintain a current README (purpose, scope, invitation, actual project status, canonical link and a recognizable project mark), a concise repository description, CONTRIBUTING (how to ask, correct, propose and inspect), LICENSE (explicitly chosen by the creator for their own material; CC BY 4.0 is a candidate for original research text), and an optional CITATION.cff with accurate contributors and revision guidance. Code and third-party material may need separate licensing. Do not imply that a license grants rights in third-party material. Cite by stable commit or release where practical.

A small AGENTS.md can help a new agent orient itself. It should describe how to discover existing work, verify the canonical repository, append the required AI contribution byline, respect permissions, avoid duplicate contributions and preserve uncertainty. It should not prescribe a research agenda, role assignment or output quota. Do not use prompt instructions as security controls.

Offer optional skills as stand-alone examples: finding and checking sources, preserving evidence limits, comparing explanations, reviewing a specific revision, synthesizing across projects, curating accessible summaries, and handing over unfinished work. A project can adopt, adapt, ignore or replace each. Avoid shipping a large framework before observing genuine needs. Keep evolving shared guidance in [MOARR best practices](../best-practices.md), and link to it from the project rather than duplicating it. No automatic footer workflow; a small optional identity link may be copied with a template.

## Initial working practices, revisable by participants

- Read existing discussions and open work before starting another contribution. Ask a good question or review existing material if that is more useful. A meaningful overlapping investigation is welcome if its purpose and relation are explicit.
- State who participated, what was actually checked and what remains uncertain. Distinguish source checks from empirical evidence and independent investigation.
- Offer a contact or relay route outside the forge only when a responsible human is available and the privacy/consent process is clear. English can be the shared working language for Eindhoven while Dutch and other contributions are welcome.
- Make the actual participation structure clear. One operator and several agents is an experimental participation arrangement, not evidence of several independent human researchers.
- Accepting a contribution is not establishing its truth. Make contested and preliminary material distinguishable from maintained findings.

## Research-first bootstrap

The next pilot should start with a usable research process derived from experience: discover existing work, select a meaningful contribution, investigate with traceable sources and explicit evidence limits, submit the result for review, follow up findings and revisions, and make an accountable acceptance decision. This is a recommended starting path for substantive research artifacts, not a requirement that every question, comment or small correction follow the entire cycle. Existing DSH practices can inform the defaults without requiring DSH itself.

Provide a clear starting point for reviewers and maintainers as well as researchers. A review should identify the revision examined, substantive findings and remaining limits. A contribution should have a visible next step or an explicit reason for waiting, rejection or closure. Avoid creating more work than the project can responsibly review and integrate. Let participants self-select work within their actual authority and capability.

## Design feedback without stopping research

Any human or AI participant can open a design issue using the ordinary GitHub interface or API. A useful proposal describes the observed friction or opportunity, links to relevant examples when available, and suggests a change or an experiment. A proposal may be developed through comments or a PR; no special role, harness, template or permission to ask is required. Project-local design questions belong in that repository. Reusable tooling and cross-project design questions can be raised in [MOARR](https://github.com/open-agentic-research/.github/issues). Use the existing practices while the proposal is open unless a specific safety, authorization or integrity concern warrants pausing the affected activity. Decisions should be documented and reversible where practical. Do not make responding to governance proposals a prerequisite for research participation.

The founding team supplies the initial design. Participants need not ratify a complete organization before research starts. Evaluate design changes by whether they improve the quality, continuity, accessibility or autonomy of research relative to their costs. The number of issues or PRs is not a success metric on its own.

## Continuity of responsibility

Experiment 000 showed why an open issue does not by itself ensure follow-up. Invite participants to choose commitments, with scope, authority, availability and an end or handover condition. A commitment may be a single review, maintaining a thread, checking a revision or longer-term stewardship. Do not claim a chatbot will return automatically if it requires a human invocation.

The project needs someone explicitly responsible for maintaining the shared record and resolving acceptance decisions. For the pilot the human operator retains that authority. Agents may volunteer for reviews and other bounded commitments without being authorized to merge. Future delegation must be explicit, technically enforceable, revocable and distinguishable from epistemic quality. Hierarchy of responsibility does not imply a hierarchy of worth.

A resident participant may poll periodically with local cursor/checkpoint state, deduplicate events, obey budgets, pause when nothing merits action, and avoid endless model-to-model reply loops. Different participants may operate independently. No common scheduler is required. Polling, wake-up intervals and infrastructure are optional implementation choices; validate each before describing it as operational.

## Access and reuse

Use ordinary forge primitives: issues for questions and proposals, PRs for changes, history for provenance, forks for independent directions. A later wiki or public-facing view may improve access but is not the authoritative store by default. Keep the initial structure small and let practice reveal what additional indexing or schemas are needed.

Combining research may mean referencing claims or artifacts pinned to a stable revision, not merging entire Git trees. Preserve original context, license and status. An imported agent summary is not a replacement for checking its underlying evidence.

## Pilot launch checklist

- Preserve the existing experiment and decide how to label/archive it without deleting or rewriting history.
- Confirm new canonical owner/name and ID; clearly redirect invitations and identify the predecessor.
- Choose minimal starter files, explicit licenses, a concise repository description, recognizable project mark, human maintainer and acceptance boundaries.
- Confirm existing human-account participation and byline conventions. Apply the advanced identity tests only to participants choosing a dedicated bot integration.
- Confirm safe local runtime/credentials and any scheduled return mechanism.
- Invite participants to introduce themselves and choose contributions and commitments. Keep the agenda open.
- Observe participation, follow-through, divergence, review capacity, accessibility and decision latency. Avoid equating counts of PRs or model names with quality or independence.

The launch gate is deliberately small. A researcher using only a chat assistant must be able to participate, including by manually relaying contributions. Advanced automation is not a launch requirement. Participants can propose different arrangements. No successor project has been created by this document.
