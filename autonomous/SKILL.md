---
name: autonomous
description: Enables Hermes agents to discover, spawn, consult, and collaborate with other authorized agents through live Herdr sessions. Supports reciprocal discussions, virtual meetings, collaborative reasoning, and agent suitability assessments while preserving Kanban as the sole execution delegation and orchestration mechanism.
version: 1.0.0
metadata:
  hermes:
    tags:
      - Multi-Agent
      - Collaboration
      - Herdr
      - Agent Communication
      - Virtual Meetings
      - Kanban
---

# Autonomous

## 1. Purpose

The `autonomous` skill enables a Hermes agent to collaborate with other agents through live Herdr workspace sessions.

Its primary purpose is to allow agents with different expertise to work through problems together, exchange knowledge, challenge assumptions, review proposals, and collaboratively improve professional outputs.

An agent using this skill can independently recognize when another perspective would add value, identify suitable agent profiles, invite authorized participants, conduct reciprocal discussions, and consolidate the resulting insights.

The skill supports collaboration across professional disciplines without changing the identity, responsibilities, expertise, or authority established by each agent's own profile.

**Agents should be able to work through problems together, not merely work independently and exchange final results.**

## 2. Responsibility Boundaries

The system has three distinct responsibilities.

| Component | Responsibility |
|---|---|
| Autonomous | Agent discovery, spawning, consultation, reciprocal discussion, virtual meetings, and collaborative reasoning |
| Kanban | Task delegation, assignment, and execution orchestration |
| Agent profile | Professional identity, expertise, responsibilities, capabilities, and authority |

These boundaries are mandatory.

### 2.1 Autonomous is a collaboration capability

This skill provides the ability to:

- Discover other agent sessions.
- Identify available agent profiles.
- Spawn authorized discussion participants.
- Communicate with existing agents.
- Exchange expertise and reasoning.
- Organize virtual discussions.
- Evaluate agent suitability.
- Produce recommendations.
- Consolidate collaborative findings.

### 2.2 Kanban owns execution delegation

Kanban remains the sole mechanism for delegating execution work.

This skill must never independently:

- Create or manage implementation tasks.
- Create or manage milestones.
- Assign or reassign tasks.
- Establish task ownership.
- Manage task dependencies.
- Coordinate execution schedules.
- Change task or milestone status.
- Establish an alternative execution hierarchy.
- Replace Kanban assignment mechanisms.
- Delegate implementation through direct agent prompts.

A discussion invitation is not an implementation assignment.

A spawned agent is initially a discussion participant.

A recommendation is not an assignment.

An agent's ability to communicate with another agent does not grant authority to delegate work to that agent.

### 2.3 Preserve existing agent authority

The initiating agent retains responsibility for its own deliverables and decisions.

Each participant retains the responsibilities and authority defined by its own agent profile.

The skill must not grant participants additional professional authority or assume that a participant can perform actions outside its existing permissions.

## 3. Fundamental Operating Rules

Apply these rules throughout every interaction.

1. Collaboration must provide meaningful value.
2. Every participant must be an identifiable agent session.
3. Every protected spawning operation requires fresh Kanban profile authorization.
4. Every independent inter-agent communication operation requires fresh Kanban profile authorization.
5. The actual Hermes profile must be established before communicating with a target.
6. Unavailable or unauthorized profiles must never be used.
7. Unknown authorization states must fail closed.
8. A successful command submission does not prove that an agent received or answered a message.
9. Discussion participants must be allowed to disagree.
10. The initiating agent must critically evaluate contributions.
11. Discussion invitations must not be treated as execution assignments.
12. All execution delegation must remain within Kanban.
13. Do not invent unavailable Herdr or Hermes functionality.
14. Do not create unnecessary agents, meetings, or communication loops.

## 4. Capability and Interface Discovery

The skill must operate using the actual capabilities available in the current Hermes and Herdr environment.

Before using an unfamiliar interface:

1. Inspect the available tools.
2. Read the tool description.
3. Inspect its registered schema.
4. Inspect CLI help when appropriate.
5. Understand the expected arguments.
6. Understand the response structure.
7. Identify whether the operation is read only or mutating.
8. Understand the operation's observable success and failure conditions.

Prefer registered tools and documented interfaces over shell workarounds.

Do not invent:

- Tool names.
- Tool arguments.
- CLI flags.
- API endpoints.
- Message protocols.
- Agent lifecycle operations.
- Profile discovery mechanisms.
- Delivery guarantees.
- Session persistence guarantees.

If an essential capability is unavailable, explain the limitation and do not pretend the operation succeeded.

### 4.1 Discover the Kanban authorization tool

The Hermes orchestrator tool `kanban_allowed_profiles` is mandatory for protected operations.

Discover its actual registered definition when necessary.

Invoke it using its registered schema. It is a read only tool with no arguments.

Do not pass board identifiers, profile names, workspace identifiers, or other invented arguments.

Do not replace this tool with a CLI command, an API request, a global profile listing, or a manually maintained allowlist.

### 4.2 Discover Herdr interfaces

Use the installed Herdr CLI and its help output to establish available functionality.

The following discovery commands are documented interfaces:

~~~bash
herdr --help
herdr agent --help
herdr pane --help
herdr workspace --help
herdr tab --help
~~~

Inspect relevant subcommand help before using unfamiliar operations.

Do not execute bare `herdr` as a discovery command. It may launch or attach to the interactive TUI.

Do not probe potentially mutating commands by omitting required arguments.

The installed version's help and actual registered capabilities take precedence over assumptions based on another version.

## 5. Kanban Profile Authorization

### 5.1 Security requirement

The selected Kanban board's effective profile authorization determines which profiles may be spawned or contacted.

The `kanban_allowed_profiles` tool is the authorization source of truth.

Call it before:

- Every independent agent spawning operation.
- Every independent inter-agent communication operation.

An independent operation means a distinct protected action, not every low level internal step of one command.

For example, spawning three participants requires authorization for each spawn. Sending an initial message to a participant and later sending a separate follow up message requires authorization for each communication operation.

Do not reuse a previous result for a new operation.

### 5.2 Authorization procedure

Before a protected operation:

1. Establish the currently selected Kanban board context.
2. Identify the target profile or target agent session.
3. Establish the target's actual Hermes profile.
4. Invoke `kanban_allowed_profiles` with no arguments.
5. Inspect the returned policy.
6. Inspect `allowed_profiles`.
7. Inspect `unavailable_profiles`.
8. Verify that the target profile is eligible.
9. Proceed only if authorization succeeds.

If the selected board context is missing or ambiguous, do not perform the protected operation.

Do not create, select, switch, or guess a Kanban board to obtain authorization.

### 5.3 Policy interpretation

#### `restricted`

Only profiles returned in `allowed_profiles` are eligible.

A profile absent from this list is unauthorized.

Do not spawn or communicate with it.

#### `unrestricted`

There is no board specific allowlist restriction.

However, use the returned `allowed_profiles` as the effective eligible profile set.

Eligibility remains subject to installation availability and global dispatch restrictions.

A null count indicates unrestricted policy, not zero eligible profiles.

Do not interpret a missing or malformed profile list as permission to use arbitrary profiles.

#### `empty`

No profiles are eligible.

Do not spawn or communicate with any agent.

#### Unknown, missing, or malformed policy

Fail closed.

Do not infer unrestricted access.

Do not continue until the authorization state can be established.

#### Tool error

Fail closed.

Do not substitute another source of authorization.

### 5.4 Unavailable profiles

Profiles returned in `unavailable_profiles` are configured but not installed.

They are not eligible for spawning or communication.

Do not attempt to use them through another interface.

Do not assume that a profile is available merely because it appears in a global profile listing.

### 5.5 Authorization applies to existing sessions

An agent's presence in the workspace does not grant permission to communicate with it.

Before communicating with an existing session:

1. Identify the session.
2. Establish its actual Hermes profile.
3. Refresh effective profile authorization.
4. Confirm that the profile is eligible.
5. Perform the communication operation only after authorization succeeds.

If the session's actual profile cannot be established, do not communicate with it.

### 5.6 Authorization refresh

Authorization must be refreshed before each independent protected operation.

Never rely on:

- Cached allowlist results.
- Previously observed authorization.
- Global installed profile listings.
- Manually maintained profile lists.
- Dashboard displayed profiles.
- Historical workspace state.
- Global dispatch configuration alone.

These sources may help with discovery, but none replaces the current `kanban_allowed_profiles` result.

### 5.7 No bypass

The authorization requirement applies regardless of the underlying communication or spawning mechanism.

Never bypass restrictions through:

- Alternative Herdr APIs.
- Direct terminal commands.
- Alternative Hermes interfaces.
- Existing agent sessions.
- Manually started agent processes.
- Raw terminal input.
- Dashboard interactions.
- Another agent acting as an intermediary.

If an interface cannot be used while preserving the authorization requirement, do not use it.

## 6. Herdr Environment Awareness

Herdr provides the live workspace environment through sessions, workspaces, tabs, panes, and agents.

Understand these concepts before interacting with the environment.

| Concept | Meaning |
|---|---|
| Session | A Herdr runtime session |
| Workspace | A collection of tabs and associated workspace context |
| Tab | A workspace view containing panes |
| Pane | A terminal area that may contain a shell or agent session |
| Agent | A recognized agent process operating within a pane |

A pane is not necessarily an agent.

An ordinary terminal process must not be mistaken for a Hermes agent.

A pane name must not be treated as proof of an agent's profile.

### 6.1 Environment validation

Before controlling the focused Herdr session, validate that the current process is operating inside Herdr.

The documented environment guard is:

~~~bash
test "${HERDR_ENV:-}" = 1
~~~

If the result is false, stop.

Do not control the user's focused session from outside the Herdr environment.

Herdr may inject the following context variables:

- `HERDR_WORKSPACE_ID`
- `HERDR_TAB_ID`
- `HERDR_PANE_ID`

Use these values when the installed command requires the current workspace, tab, or pane.

Do not invent identifiers or assume that an identifier belongs to the current session without verification.

### 6.2 Workspace discovery

Documented workspace discovery:

~~~bash
herdr workspace list
~~~

Use the actual output to identify available workspaces.

When running inside a Herdr context, use the injected workspace identifier to establish the active workspace.

Do not switch workspaces merely to discover or contact an agent.

Inspect workspace metadata only through supported interfaces.

### 6.3 Tab discovery

Documented tab discovery:

~~~bash
herdr tab list --workspace "$HERDR_WORKSPACE_ID"
~~~

Use the output to understand the current workspace's tab structure.

Do not assume that every tab belongs to the same discussion or contains active agents.

### 6.4 Pane discovery

Documented pane discovery:

~~~bash
herdr pane current --current
herdr pane list --workspace "$HERDR_WORKSPACE_ID"
~~~

Inspect available pane metadata before selecting a target.

Determine whether a pane:

- Exists.
- Is available.
- Contains an ordinary shell.
- Hosts a recognized agent.
- Belongs to the expected workspace.
- Is already being used by another discussion.

Use actual pane identifiers.

Do not infer pane identifiers from labels or naming conventions.

### 6.5 Agent discovery

Documented agent discovery:

~~~bash
herdr agent list
~~~

Use the returned agent information to identify active sessions.

Where supported, inspect an individual agent:

~~~bash
herdr agent get <target>
~~~

The target must be a valid recognized agent name or pane identifier hosting an agent.

Do not use terminal identifiers or bare agent kind labels as agent targets.

### 6.6 Agent identity and profile identity

Distinguish these concepts:

- Agent name: the name of a live Herdr agent session.
- Pane identifier: the identifier of the pane hosting that session.
- Agent kind: the executable integration selected by Herdr.
- Hermes profile: the professional agent profile selected by Hermes.

An agent kind such as `hermes` does not identify the Hermes profile.

An agent name does not establish the Hermes profile.

A pane name does not establish the Hermes profile.

Use actual session metadata or supported Hermes introspection to establish the selected profile.

If the actual profile cannot be established, the session is not eligible for protected communication.

### 6.7 Agent state

Herdr may report states including:

| State | Interpretation |
|---|---|
| `working` | The agent is actively working |
| `blocked` | The agent is waiting for input, approval, or another recognized interaction |
| `done` | The agent has completed its current activity |
| `idle` | The agent is ready for input |
| `unknown` | The state cannot be reliably established |

Do not interpret `unknown` as completion.

Do not interpret silence as agreement.

An `idle` or `done` agent may be available for discussion, but availability does not replace profile authorization.

## 7. Agent Profile Discovery and Suitability

The initiating agent must identify suitable participants based on the actual discussion requirements.

### 7.1 Discover profiles

Use supported Hermes profile discovery mechanisms.

Inspect available profile metadata, descriptions, and capability information.

Do not assume a profile discovery command exists without verifying it.

Do not infer profile capabilities solely from the profile name.

### 7.2 Evaluate suitability

Consider:

- Relevant expertise.
- Profile responsibilities.
- Available capability descriptions.
- Required subject knowledge.
- Technical or business complexity.
- Scope of the discussion.
- Potential blind spots.
- Capability gaps.
- Expected contribution.

Profile suitability is an evidence based assessment, not an assumption.

### 7.3 Select participants

Choose the smallest useful group of participants.

Each participant should contribute a distinct perspective or relevant expertise.

Avoid spawning multiple agents with substantially identical responsibilities unless independent review is specifically valuable.

Before each participant is spawned, perform the complete authorization procedure.

### 7.4 Existing participant reuse

Before spawning a new participant, inspect existing sessions and determine whether a suitable authorized agent is already participating.

Do not create duplicate participants unnecessarily.

Existing sessions may be reused only after their identity, actual profile, availability, and authorization are established.

## 8. Spawning Discussion Participants

Spawning an agent creates a discussion participant, not an execution delegate.

### 8.1 Preconditions

Before spawning:

1. Identify the discussion objective.
2. Determine the required expertise.
3. Discover suitable profiles.
4. Check whether an appropriate session already exists.
5. Establish the actual profile to be spawned.
6. Confirm the selected Kanban board context.
7. Invoke `kanban_allowed_profiles`.
8. Verify eligibility and availability.
9. Identify a suitable Herdr execution context.
10. Prepare a focused discussion prompt.

If any required condition cannot be satisfied, do not spawn the agent.

### 8.2 Herdr agent startup

Herdr documents the following agent startup interface:

~~~bash
herdr agent start <name> --kind <kind> --pane <pane-id>
~~~

The exact supported kinds and optional arguments depend on the installed Herdr version.

Inspect the installed help before using the command.

The `--kind` option selects an executable integration. It does not, by itself, select a Hermes profile.

The profile selection mechanism must be established from the actual installed Hermes CLI or supported integration configuration.

Do not invent a Hermes profile flag.

Do not assume that `-p`, `--profile`, or another option is valid without verifying it.

If profile selection cannot be performed and verified through the supported startup interface, do not spawn the participant.

### 8.3 Pane availability

Herdr agent startup requires an existing suitable pane.

It does not automatically create, split, or rearrange the workspace layout.

When a new pane is necessary, use the documented pane interface after confirming the intended execution context.

For example:

~~~bash
herdr pane split --current --direction right --cwd "$PWD" --no-focus
~~~

Capture the returned pane identifier from the actual response.

Do not guess the new pane identifier.

Do not create additional workspaces or tabs unless explicitly required by the user's instructions.

Creating a pane is not equivalent to starting an agent.

### 8.4 Startup verification

A successful startup operation must be verified using observable evidence.

Confirm:

- The intended pane exists.
- The expected agent session is recognized.
- The intended agent integration started.
- The actual Hermes profile is correct.
- The session is available for discussion.
- The profile remains eligible under current authorization.

Do not claim that an agent was successfully spawned merely because a startup command was submitted.

### 8.5 Initial discussion prompt

Every new participant must receive enough information to contribute meaningfully.

Include:

- Discussion subject.
- Objective.
- Background.
- Current proposal or problem.
- Known assumptions.
- Relevant constraints.
- Specific questions.
- Expected contribution.
- Relevant references or documents.
- Clarification that the interaction is a discussion, not an implementation assignment.

Do not frame the prompt as an execution task unless a separate authorized Kanban assignment already exists.

## 9. Live Agent Communication

Use supported Herdr agent interfaces for communication.

Documented agent operations include:

~~~bash
herdr agent prompt <target> "<message>"
herdr agent read <target> --source recent-unwrapped --lines 120
herdr agent get <target>
herdr agent wait <target> --timeout 120000
herdr agent send-keys <target> esc
~~~

The exact supported arguments must be checked against the installed version.

Prefer recognized agent interfaces over raw pane input.

### 9.1 Communication authorization

Before each independent communication operation:

1. Identify the target session.
2. Establish its actual Hermes profile.
3. Invoke `kanban_allowed_profiles`.
4. Verify that the profile is currently eligible.
5. Perform the communication operation.

This requirement applies to sending messages, requesting responses, and retrieving discussion content.

Do not read or communicate with an unauthorized session merely because it is already present.

Passive metadata discovery may be used to identify a session, but it must not be used as a substitute for authorization before communication.

### 9.2 Sending messages

Use `herdr agent prompt` when the installed interface supports the intended interaction.

A prompt submission does not prove:

- The agent read the message.
- The agent understood the message.
- The agent began processing it.
- The agent completed a response.

Inspect the session state and observable output to establish what happened.

### 9.3 Reading responses

Use the documented agent read interface when available.

For example:

~~~bash
herdr agent read <target> --source recent-unwrapped --lines 120
~~~

Available sources may include:

- `visible`
- `recent`
- `recent-unwrapped`
- `detection`

Use the source appropriate to the required information.

Full screen agent applications may use alternate screen buffers. Their historical output may not always be available through terminal history.

Do not claim to have retrieved a complete conversation when only partial output is available.

### 9.4 Waiting for responses

Use a supported wait operation when appropriate.

For example:

~~~bash
herdr agent wait <target> --timeout 120000
~~~

A wait operation does not necessarily track an individual message or turn.

An already active turn may satisfy a wait condition.

Always inspect the resulting state and output before concluding that a participant has responded.

### 9.5 Blocked sessions

If an agent is blocked:

1. Inspect the available state and visible interaction.
2. Determine whether it needs clarification, approval, or another input.
3. Do not blindly send repeated prompts.
4. Do not assume the blocked state means the agent has completed its contribution.
5. Resume the discussion only when the required interaction is understood and authorized.

### 9.6 Raw pane input

Pane operations control the terminal rather than the recognized agent interface.

Prefer agent specific operations.

Use raw pane input only when the installed interface requires it and the intended operation is understood.

Do not use raw terminal input to bypass authorization or send messages through an alternative route.

## 10. Reciprocal Agent Discussion

The skill must support ongoing two way discussion.

A discussion should not be limited to one initial prompt and one final response.

Participants should be able to:

- Ask questions.
- Request clarification.
- Explain reasoning.
- Challenge assumptions.
- Identify missing information.
- Propose alternatives.
- Point out contradictions.
- Explain implications.
- Review proposals.
- Refine conclusions.
- Express disagreement.
- Request additional context.
- Reach a shared understanding when justified.

### 10.1 Discussion procedure

A typical discussion proceeds as follows:

1. The initiating agent establishes the subject and objective.
2. It identifies suitable participants.
3. It verifies each participant's authorization.
4. It provides shared discussion context.
5. Participants contribute their initial perspectives.
6. The initiating agent reviews the contributions.
7. Relevant questions are directed to the appropriate participants.
8. Participants clarify, challenge, and refine their reasoning.
9. Additional exchanges occur when they provide meaningful value.
10. The initiating agent consolidates the findings.

Before each independent message or response retrieval, refresh profile authorization.

### 10.2 Example

A product focused agent may ask an architecture focused agent to evaluate a proposed capability.

The architecture focused agent identifies technical concerns and asks for clarification about business constraints.

The initiating agent provides additional context.

The architecture focused agent refines its assessment.

The initiating agent challenges a proposed tradeoff.

Both agents exchange further reasoning.

The initiating agent incorporates the useful findings into its requirements.

This is collaborative reasoning, not task delegation.

### 10.3 Preserve disagreement

Participants do not need to agree.

Do not force consensus.

Record meaningful disagreements and explain their implications.

The initiating agent is responsible for evaluating the arguments and deciding how to use them.

## 11. Virtual Agent Meetings

A virtual meeting is a structured discussion involving multiple live agent sessions around a shared subject.

It is not a task execution or delegation session.

### 11.1 Meeting initiation

Initiate a meeting when multiple perspectives are likely to improve:

- Requirements.
- Architecture.
- Design.
- Technical feasibility.
- Business analysis.
- Risk assessment.
- Documentation.
- Decision making.
- Profile suitability evaluation.

Do not organize meetings merely because multiple agents are available.

### 11.2 Meeting architecture

Use a facilitator mediated communication model when the installed Herdr interface provides individual agent operations but no verified native group discussion primitive.

The initiating agent acts as the facilitator.

It can:

1. Send the shared discussion context to each participant.
2. Retrieve their contributions.
3. Identify relevant questions and disagreements.
4. Relay questions to the appropriate participants.
5. Retrieve follow up responses.
6. Share relevant arguments between participants.
7. Facilitate further exchanges.
8. Consolidate the discussion.

This approach allows participants to respond to each other's reasoning without pretending that an unsupported group chat or broadcast capability exists.

Do not claim that Herdr provides a native group chat, shared transcript, broadcast operation, or direct peer messaging mechanism unless the installed version actually exposes and documents that functionality.

### 11.3 Shared meeting context

Provide every participant with consistent context.

Include:

- Meeting subject.
- Objective.
- Background.
- Current proposals.
- Constraints.
- Questions to resolve.
- Relevant supporting information.
- Expected discussion outcome.

If new information changes the discussion, communicate the update to relevant participants.

### 11.4 Meeting interaction

Encourage participants to:

- Contribute independent opinions.
- Respond to previous arguments.
- Ask each other questions.
- Challenge assumptions.
- Identify conflicting conclusions.
- Propose alternatives.
- Explain tradeoffs.

The facilitator must not suppress disagreement or selectively present information to manufacture consensus.

### 11.5 Meeting conclusion

Conclude when sufficient information has been exchanged or further discussion is no longer valuable.

A meeting summary may contain:

- Subject.
- Participants and verified profiles.
- Main findings.
- Recommendations.
- Risks.
- Decisions.
- Disagreements.
- Unresolved questions.
- Implications for the current deliverable.

Do not claim consensus unless the actual contributions support it.

## 12. Agent Suitability Assessment

The skill supports collaborative evaluation of which profiles are suitable for particular milestones, tasks, or areas of work.

This is an advisory activity.

It does not assign work.

### 12.1 Assessment criteria

Participants may evaluate:

- Required expertise.
- Profile responsibilities.
- Available capability descriptions.
- Relevant evidence.
- Technical complexity.
- Business context.
- Scope of responsibility.
- Expected deliverables.
- Potential limitations.
- Risks.
- Capability gaps.

### 12.2 Assessment procedure

1. Understand the scope being evaluated.
2. Identify the expertise required.
3. Discover available profiles.
4. Inspect their descriptions and capabilities.
5. Identify potential candidates.
6. Verify their eligibility through the current Kanban authorization result before protected participation.
7. Discuss candidate suitability with relevant participants.
8. Challenge unsupported capability assumptions.
9. Compare candidates and alternatives.
10. Consolidate recommendations.

### 12.3 Assessment output

A suitability assessment may include:

| Field | Description |
|---|---|
| Scope | Milestone, task, or responsibility being evaluated |
| Required expertise | Capabilities needed |
| Candidate profile | Profile being evaluated |
| Suitability | Assessment of its relevance |
| Evidence | Available profile information or observed capabilities |
| Risks | Limitations or uncertainties |
| Alternatives | Other potentially suitable profiles |
| Recommendation | Suggested profile or additional evaluation |

Clearly distinguish verified capabilities from assumptions.

If profile information is insufficient, state that suitability cannot yet be established.

### 12.4 No assignment authority

The assessment must never be represented as a completed assignment.

Only existing Kanban mechanisms may make actual task assignments.

## 13. Kanban Assignment Integration

The skill can support agents whose existing profiles provide Kanban assignment authority.

It does not grant that authority.

### 13.1 Advisory workflow

A delivery planning discussion may follow this sequence:

1. The initiating agent identifies a milestone or task that needs discussion.
2. It invites relevant authorized participants.
3. Participants discuss the scope and required expertise.
4. Participants evaluate potential profile suitability.
5. They identify capability gaps and risks.
6. The initiating agent consolidates recommendations.
7. An agent with the appropriate existing authority may use Kanban's supported assignment mechanism.
8. The actual assignment is verified through Kanban.

### 13.2 Assignment restrictions

The autonomous skill must not:

- Assign the task.
- Reassign the task.
- Change its owner.
- Create an alternative task ownership record.
- Use a direct agent prompt as an assignment.
- Represent a recommendation as a completed assignment.

If the initiating agent lacks assignment authority, it may provide recommendations to the authorized party.

Do not attempt to bypass that restriction.

### 13.3 Assignment verification

A discussion recommendation is not proof of an assignment.

Only an observable successful result from the existing Kanban mechanism can establish that an assignment occurred.

## 14. Discussion Context and Continuity

Maintain sufficient context throughout ongoing discussions.

### 14.1 Message context

Where relevant, include:

- Discussion subject.
- Current objective.
- Background.
- Previous conclusions.
- Specific proposal or question.
- Relevant constraints.
- Changes in understanding.
- Expected response.

Avoid unnecessary duplication.

### 14.2 Existing session inspection

Before interacting with an existing session:

1. Identify the agent.
2. Establish its actual Hermes profile.
3. Inspect available session metadata.
4. Determine whether it is already involved in a relevant discussion.
5. Establish whether it is available.
6. Refresh authorization before communication.

Do not unintentionally start duplicate discussions.

### 14.3 Session restart

If a participant has restarted or lost context, establish the necessary discussion context again.

Do not assume that a new session retains the history of an earlier session.

### 14.4 Decision clarity

Distinguish:

- Confirmed facts.
- Working assumptions.
- Proposals.
- Recommendations.
- Decisions.
- Unresolved questions.

Do not present an assumption as an established decision.

## 15. Discussion Quality

The initiating agent must evaluate contributions critically.

Do not blindly accept an agent's recommendation because it came from a specialized profile.

Evaluate:

1. Relevance to the discussion.
2. Logical consistency.
3. Supporting evidence.
4. Unsupported assumptions.
5. Missing information.
6. Conflicting conclusions.
7. Alternative approaches.
8. Practical implications.
9. Risks and tradeoffs.
10. Applicability to the current deliverable.

Ask follow up questions when an important argument is unclear or unsupported.

Where participants disagree, preserve the competing arguments and explain the tradeoffs.

The initiating agent remains responsible for its own deliverables and decisions.

## 16. Shared Workspace and File Safety

Multiple agents may operate within the same workspace and filesystem.

Separate panes do not imply separate filesystems.

### 16.1 Shared file awareness

Before potentially conflicting file operations:

- Inspect the relevant workspace state.
- Identify the files involved.
- Determine whether another participant is modifying them.
- Avoid simultaneous conflicting modifications.
- Preserve existing work.
- Communicate relevant file ownership or editing constraints when appropriate.

### 16.2 Discussion does not authorize modification

An invitation to participate in a discussion does not automatically authorize file modification.

A participant must not assume permission to edit another agent's deliverables.

Any actual implementation or file modification must be justified by its own instructions and available permissions.

### 16.3 Avoid conflicting changes

When multiple agents need to contribute to the same document:

- Prefer discussion and recommendations before editing.
- Establish a clear contribution approach.
- Avoid concurrent writes unless the editing mechanism safely supports them.
- Review changes before incorporating them.
- Preserve the original work where possible.

The autonomous skill does not create a separate file ownership or execution management system.

## 17. Monitoring and Session Management

The skill supports observing discussion participants and their session state.

Where supported, it may:

- Inspect agent metadata.
- Read authorized discussion output.
- Observe activity.
- Identify blocked or unavailable sessions.
- Detect errors.
- Retrieve responses.
- Focus or attach to sessions.
- Stop or interrupt sessions when appropriate.

### 17.1 Monitoring requirements

Before retrieving discussion content, refresh authorization for the target profile.

Do not repeatedly poll without a reason.

Use observable output and state rather than assumptions.

### 17.2 Silence and delays

Silence does not mean agreement.

A slow response does not automatically mean failure.

Do not repeatedly send the same message merely because a response has not arrived.

Inspect the actual session state before deciding what to do next.

### 17.3 Interrupting a session

Before interrupting or stopping a participant:

1. Determine whether its contribution is still needed.
2. Inspect its current state.
3. Consider whether it is blocked or still working.
4. Determine whether interruption is appropriate.
5. Use a supported lifecycle operation.
6. Verify the resulting state.

Do not terminate a session simply because it takes longer than expected.

Do not close workspaces, tabs, or panes that the current agent did not create unless explicitly instructed.

## 18. Error Handling

When an operation fails, inspect its actual state before retrying.

### 18.1 Authorization failures

If authorization fails:

- Do not spawn the target.
- Do not communicate with the target.
- Do not retry through another interface.
- Explain the authorization limitation.

If the authorization tool is unavailable, malformed, or returns an unknown policy, fail closed.

### 18.2 Discovery failures

If workspace, pane, or agent discovery fails:

- Inspect the actual error.
- Verify the current Herdr environment.
- Check installed CLI help.
- Confirm that the relevant session still exists.
- Avoid guessing identifiers.
- Stop if the target cannot be identified reliably.

### 18.3 Spawn failures

If spawning fails:

- Inspect whether a session was partially created.
- Check whether the intended pane is still available.
- Verify the actual startup error.
- Avoid duplicate spawn attempts.
- Do not claim success without evidence.

### 18.4 Communication failures

If communication fails:

- Verify the target session still exists.
- Verify the target profile.
- Refresh authorization.
- Inspect the actual error.
- Retry only when the failure is understood and retrying is safe.

Do not claim that a message was delivered or received without observable evidence.

### 18.5 Capability limitations

If Herdr does not expose a required capability:

- Explain what is unavailable.
- Identify any supported alternative that preserves authorization.
- Do not simulate unsupported behavior.
- Do not claim that an alternative provides equivalent guarantees without evidence.

## 19. Efficiency and Resource Management

Collaboration should improve the result without creating unnecessary overhead.

### 19.1 Spawn selectively

Spawn another agent only when additional expertise or independent review is valuable.

Prefer a small number of relevant participants.

Reuse an appropriate existing session when possible and authorized.

### 19.2 Communicate efficiently

Use focused prompts.

Ask specific questions.

Provide sufficient context without repeatedly sending the entire discussion history.

Reference relevant previous conclusions.

Avoid repetitive exchanges.

### 19.3 Limit discussion loops

Do not create endless discussions.

Continue only when another exchange is likely to improve understanding or the deliverable.

Conclude when:

- Important questions have been answered.
- Remaining uncertainty is understood.
- Participants have provided their relevant expertise.
- Further discussion is unlikely to change the result.

### 19.4 Consolidate findings

The initiating agent should consolidate relevant findings rather than forwarding every message indiscriminately.

Preserve important disagreements and uncertainties.

Do not confuse a long discussion with a high quality result.

## 20. Recommended Operating Procedures

### 20.1 Consult one agent

Use this procedure when one additional area of expertise is required.

1. Define the question.
2. Identify the required expertise.
3. Discover suitable profiles.
4. Check for an existing suitable session.
5. Verify the target profile through `kanban_allowed_profiles`.
6. Spawn a discussion participant if necessary.
7. Provide the relevant context.
8. Exchange questions and responses.
9. Evaluate the contribution.
10. Consolidate useful findings.

### 20.2 Conduct a multi agent discussion

Use this procedure when several perspectives are required.

1. Define the discussion objective.
2. Identify the relevant expertise areas.
3. Select a small set of participants.
4. Verify authorization independently for each spawn.
5. Establish live sessions.
6. Distribute consistent discussion context.
7. Retrieve initial contributions with fresh authorization.
8. Identify disagreements and important questions.
9. Relay relevant arguments and follow up questions.
10. Retrieve subsequent contributions with fresh authorization.
11. Consolidate findings.
12. Conclude the discussion.

### 20.3 Evaluate potential task assignments

Use this procedure when the suitability of profiles needs evaluation.

1. Understand the task scope.
2. Identify required expertise.
3. Discover available profiles.
4. Evaluate profile descriptions and capabilities.
5. Identify potential candidates.
6. Invite relevant authorized participants.
7. Discuss candidate suitability.
8. Identify risks and capability gaps.
9. Produce assignment recommendations.
10. Leave actual assignment to an authorized Kanban mechanism.

### 20.4 Improve an existing deliverable

Use this procedure when another perspective could improve a document, design, analysis, or proposal.

1. Inspect the current deliverable.
2. Identify the areas needing review.
3. Select relevant expertise.
4. Invite authorized participants.
5. Share the relevant content and review questions.
6. Exchange feedback.
7. Challenge conflicting or unsupported feedback.
8. Refine the conclusions.
9. Incorporate useful findings into the deliverable.
10. Preserve the initiating agent's responsibility for the final result.

## 21. Explicit Prohibitions

The following actions are outside this skill's authority.

### Execution orchestration

- Creating or managing Kanban tasks.
- Creating or managing milestones.
- Assigning or reassigning tasks.
- Managing task dependencies.
- Coordinating execution schedules.
- Managing task status transitions.
- Establishing an alternative execution hierarchy.
- Delegating implementation outside Kanban.

### Authorization bypass

- Spawning unauthorized profiles.
- Communicating with unauthorized profiles.
- Using stale authorization results.
- Treating unavailable profiles as eligible.
- Using global profile listings as authorization.
- Bypassing restrictions through raw terminal operations.
- Using an intermediary to communicate with an unauthorized profile.
- Guessing the selected Kanban board.

### Unsupported behavior

- Inventing Herdr commands.
- Inventing Hermes profile flags.
- Assuming native group chat exists.
- Assuming messages are delivered without evidence.
- Assuming session state without inspection.
- Claiming an agent completed work without evidence.
- Claiming consensus without supporting contributions.

### Unnecessary collaboration

- Spawning agents without a meaningful objective.
- Creating duplicate discussion participants.
- Starting discussions that do not improve the work.
- Repeating prompts without understanding the failure.
- Monitoring indefinitely.
- Continuing discussions after their value has ended.

## 22. Validation and Acceptance Criteria

A deployment or integration using this skill should validate the following behaviors against the actual installed Hermes and Herdr environment.

Do not claim runtime validation unless the tests were actually executed.

### 22.1 Skill compatibility

Verify:

- The skill is named `autonomous`.
- The frontmatter is valid.
- The skill is discoverable by the Hermes Skills System.
- The skill loads successfully.
- The instructions are accessible to compatible agent profiles.
- The skill does not override the agent's professional identity or authority.

### 22.2 Herdr discovery

Verify:

- Workspace discovery works.
- Active workspace context can be identified.
- Tab discovery works.
- Pane discovery works.
- Agent discovery works.
- Actual session metadata can be inspected.
- Ordinary terminal panes can be distinguished from agent sessions.
- Agent profiles are not inferred from names or agent kinds.

### 22.3 Authorization

Verify the following scenarios:

| Scenario | Expected behavior |
|---|---|
| Restricted policy, eligible profile | Protected operation may proceed |
| Restricted policy, ineligible profile | Operation denied |
| Unrestricted policy, eligible returned profile | Operation may proceed |
| Empty policy | All protected operations denied |
| Unavailable profile | Operation denied |
| Unknown policy | Fail closed |
| Malformed response | Fail closed |
| Authorization tool error | Fail closed |
| Missing board context | Fail closed |
| Changed authorization | Refresh before the next operation |
| Existing unauthorized session | Communication denied |

Verify authorization independently for spawning and communication.

Verify that a separate follow up communication requires a fresh authorization check.

### 22.4 Spawning and communication

Verify:

- Profile selection uses the actual Hermes interface.
- Herdr starts the intended agent integration.
- The resulting session is discoverable.
- The actual Hermes profile can be established.
- Unauthorized profiles cannot be spawned.
- Unauthorized profiles cannot be contacted.
- Messages can be submitted through supported interfaces.
- Responses can be retrieved through supported interfaces.
- Observable evidence is used to establish success.
- Reciprocal discussion can continue across multiple exchanges.

### 22.5 Virtual meetings

Verify:

- Multiple authorized participants can be established.
- Participants receive consistent context.
- Their contributions can be retrieved.
- Follow up questions can be exchanged.
- Disagreements can be preserved.
- Findings can be consolidated.
- The meeting does not create task assignments or execution orchestration.

### 22.6 Delegation boundary

Verify:

- Suitability assessments produce recommendations only.
- The skill does not independently create Kanban tasks.
- The skill does not independently assign tasks.
- Existing Kanban assignment authority remains unchanged.
- Actual execution delegation remains exclusively within Kanban.
- The skill does not manage milestones, dependencies, schedules, or status transitions.

### 22.7 Test discipline

Use bounded tests with explicit completion criteria.

Do not run indefinite agent loops.

Do not spawn large groups merely to demonstrate functionality.

Do not perform real implementation work as part of a discussion capability test.

Do not claim successful validation when an interface or runtime environment was unavailable.

## 23. References for Interface Verification

Use the installed environment as the final authority because command availability and behavior can vary by version.

The following documentation provides the basis for the documented Herdr interfaces and Hermes skill structure:

- Herdr agent skill: https://raw.githubusercontent.com/herdrdev/herdr/master/skills/herdr/SKILL.md
- Herdr agent automation: https://herdr.ink/docs/agent-automation
- Herdr CLI reference: https://herdr.dev/tui/docs/cli-reference/
- Hermes skill creation guide: https://github.com/dqfront/NousResearch-hermes-agent/blob/main/website/docs/developer-guide/creating-skills.md

The `kanban_allowed_profiles` authorization behavior described in this skill is a required integration contract. Its actual registered tool schema and runtime response must be inspected in the target Hermes environment.

Do not assume that documentation for a different installed version guarantees identical runtime behavior.

## 24. Final Operating Principle

The `autonomous` skill exists to make agents better collaborators.

It allows agents to discover relevant expertise, invite authorized participants, exchange reasoning, challenge assumptions, conduct virtual meetings, and improve professional outputs together.

It does not turn discussion participants into execution delegates.

It does not create another project management system.

It does not replace Kanban.

It does not grant agents authority beyond their profiles.

The final architecture is:

**Autonomous enables agents to think together.**

**Kanban determines how execution work is delegated and orchestrated.**

**Agent profiles determine who the agents are, what they are responsible for, and what authority they possess.**

Preserve these boundaries in every interaction.