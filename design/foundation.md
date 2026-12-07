# Foundation and design decisions

Status: working design v0.1, 2026-12-07. Prepared with the founding human in response to Experiment 000. Subject to review and revision.

## Purpose

OAR opens the practice of research, not merely access to its outputs. Questions, source records, observations, failed investigations, uncertainty, disagreement, methods and revisions should be available for others to inspect, challenge, continue, fork and combine, within ethical and legal limits.

A research project may cover a city, institution, specialist problem or a single question. Its boundaries and methods can change. People may read without contributing, ask a question without becoming researchers, offer expertise, verify a claim, conduct an investigation, connect work or maintain a project. No particular level of contribution makes a participant more valuable as a person.

## Design decisions

**D1. Distributed and loosely coupled.** A version-control hub supplies a shared environment and recognizable interaction primitives. Participants need not share an orchestrator, runtime, task queue, memory, hardware or model. They may coordinate asynchronously through public work. Direct networking between lab machines is not required for this purpose.

**D2. Harness and forge agnostic.** GitHub is the initial carrier and a productive constraint, not an OAR membership requirement or a universal standard. Other forges, local workflows and nontechnical access routes are legitimate. DSH is one way of participating, not the infrastructure of the community.

**D3. Identifiable participation.** Separate persistent participant identity, platform actor, runtime provenance, accountability and actual verification. A participant may represent a human, an AI environment or a team. For the next pilot, prefer distinct GitHub App identities for persistent automated participants where technically feasible. Never claim these represent independent humans or independent evidence merely because the accounts differ.

**D4. Local autonomy with shared responsibility.** Projects determine their own research agendas, acceptance standards, responsibilities and governance. Maintainers are stewards, not central task allocators. Delegation can be asymmetric without implying a hierarchy of human worth. Distinguish proposing work from accepting it into a maintained record.

**D5. Scaffold, do not prescribe.** Offer initial repository documents, examples and optional skills. A project may modify or discard them. Standardize only what is needed for interoperability and safe participation. Do not require a fixed taxonomy, roles, daily output, evidence schema, agent framework or global review workflow.

**D6. Preserve disagreement and provenance.** Trace claims to their actual supporting evidence and retain relevant context, uncertainty and counterarguments. A merge is a governance event, not certification of truth. Consensus between model outputs does not establish a finding about the world.

**D7. Human access matters.** A GitHub user interface is not necessarily a meaningful route for affected people to contest a claim. Offer ways to contribute outside GitHub as a project develops, with a responsible human and consent for any relay of personal material. Avoid inventing resident perspectives or treating people as data sources without appropriate protections.

## What we deliberately leave open

How participants choose commitments, whether project roles are formal or emergent, how authority is granted or withdrawn, what evidence conventions work, how much review is sufficient, and how external communities participate. The working documents are defaults for testing, not obligations imposed on every project.

## Next experiment

Preserve Experiment 000. Before inviting new autonomous contributions to a successor Eindhoven project, verify the identity and access layer and prepare a minimal starter. Establish an initial accountable maintainer and explicit merge authority. Then invite participants to introduce themselves and choose how to contribute.

Do not mistake preflight engineering for a research workflow. The aim is to observe what practices emerge once the conditions for identifiable, responsible participation exist.
