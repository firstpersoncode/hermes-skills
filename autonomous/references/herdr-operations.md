# Herdr Operations Reference

## Purpose

This document provides the technical operating procedures used by the `autonomous` Hermes skill when interacting with Herdr.

It is a supporting reference, not an independent Hermes skill.

The `autonomous` skill defines collaboration decisions, participant selection, discussion behavior, and responsibility boundaries.

This document describes the technical operations supporting those behaviors across the Herdr desktop application, `herdr-core` (`hc`), and the legacy `herdr` terminal multiplexer.

Use the actual installed Herdr, herdr-core, Herdr Desktop, and Hermes versions as the operational authority. Verify local command syntax before relying on version specific behavior.

The procedures below are based on the documented Herdr agent runtime, desktop application, legacy terminal multiplexer, and Hermes profile and skill mechanisms. They do not claim that a particular user's local installation has been tested.

---

## 1. Herdr Operating Model

Herdr has two related components and a legacy interface that must not be confused with them.

### 1.1 Herdr Core

`herdr-core`, whose command line interface is `hc`, is the terminal runtime.

It runs programs and coding agents in persistent terminals. These terminals remain available when the user closes the desktop application or disconnects from a terminal viewer.

The core provides agent and terminal operations, including:

* Starting programs and agents.
* Sending messages to running programs.
* Reading terminal output.
* Waiting for programs and child agents.
* Interrupting or terminating programs.
* Tracking terminal status.
* Connecting to other machines.
* Reading and writing files on connected machines.

The core does not arrange the desktop window, spaces, tabs, or panes.

### 1.2 Herdr Desktop

Herdr Desktop is the graphical application built on herdr-core.

It provides the visual workspace for organizing and interacting with terminals and agents.

Its concepts include:

| Entity | Meaning |
|---|---|
| Space | A workspace for work on a machine, usually associated with a repository |
| Tab | A view within a space |
| Pane | A terminal or application surface within a tab |
| Agent sidebar | A view of recognized or reporting agents across spaces |
| Layout | The arrangement of the desktop window |
| Mod | A native JavaScript extension for panels, menus, dialogs, and other desktop UI elements |

The desktop application can display agents started by another agent through `hc`.

Use the desktop application to inspect and arrange the visual workspace. Use `hc` to operate terminals and coordinate agents.

### 1.3 Legacy Herdr CLI

The older `herdr` command is a separate terminal multiplexer interface.

Its operating model includes:

| Entity | Meaning |
|---|---|
| Workspace | A legacy Herdr workspace containing tabs and panes |
| Tab | A workspace view containing panes |
| Pane | A terminal surface that can host a shell or an agent |
| Agent | A recognized agent session associated with a pane |
| Agent kind | The integration type used to recognize an agent, such as Hermes |
| Hermes profile | The configuration and identity selected when starting Hermes |

A pane can exist without hosting a recognized agent.

An agent kind and a Hermes profile are not interchangeable.

For example:

* `hermes` identifies the legacy Herdr integration kind.
* A Hermes profile name selects the intended Hermes configuration.

The legacy `herdr agent start` operation requires an existing available shell pane.

Do not apply legacy pane and agent assumptions to `hc`.

### 1.4 Choosing the Correct Interface

| Requirement | Preferred interface |
|---|---|
| Start an agent or program | `hc run` |
| Send a message to an agent | `hc send` |
| Read agent output | `hc read` |
| Wait for an agent or child | `hc wait` |
| Inspect terminal status | `hc get` or `hc ls` |
| Stop an agent process | `hc kill` |
| Interrupt the current agent turn | `hc interrupt` |
| Remove a finished terminal record | `hc rm` |
| Inspect the desktop workspace | `herdr-app` |
| Inspect desktop commands | `herdr-app commands` |
| Read desktop agent instructions | `herdr-app --skill` |
| Use legacy workspace, pane, and agent operations | `herdr` |

Prefer `hc` for new agent coordination workflows.

Use the legacy `herdr` commands only when the installed environment actually uses that older interface.

Do not assume that commands or environment variables are interchangeable between these interfaces.

---

## 2. Environment Requirements

### 2.1 Verify the Herdr Core Environment

Before executing `hc` operations, determine whether the current process is running inside herdr-core.

The primary environment variable is:

```bash
HC_TERMINAL_ID
```

Check it with:

```
printf '%s\n' "${HC_TERMINAL_ID:-}"
```

When this variable is set, it identifies the current terminal in herdr-core.

Use the actual value supplied by the active runtime.

Do not fabricate terminal identifiers.

Do not silently substitute identifiers from another session.

The absence of `HC_TERMINAL_ID` does not necessarily mean herdr-core is unavailable. An external shell can still invoke `hc` when the core is installed and running.

### **2.2 Verify the Herdr Desktop Environment**

The desktop application can be inspected separately from the core.

Use:

```
herdr-app --help
herdr-app --skill
```

The desktop CLI can also expose:

```
herdr-app ls
herdr-app status
herdr-app commands
```

These commands inspect the desktop application and its available commands.

Do not assume that the desktop application is open or that a particular window is available.

### **2.3 Discover the Local CLIs**

Before relying on version specific commands, inspect the installed interfaces.

For herdr-core:

```
hc --help
hc run --help
hc send --help
hc read --help
hc wait --help
```

For Herdr Desktop:

```
herdr-app --help
herdr-app commands
```

For the legacy Herdr CLI:

```
herdr --help
herdr agent --help
herdr pane --help
herdr workspace --help
herdr tab --help
```

For Hermes:

```
hermes --help
```

Inspect relevant subcommands when their syntax is uncertain.

Do not assume that every installation exposes identical options.

In particular, verify Hermes profile selection syntax before passing a profile argument through `hc` or legacy Herdr.

### **2.4 Identify the Installed Herdr Components**

Determine which components are installed and available.

Possible commands include:

```
command -v hc
command -v herdr-app
command -v herdr
command -v hermes
```

A command being present does not prove that its corresponding service or application is running.

Inspect the relevant version and runtime status before relying on it.

Do not assume that installing Herdr Desktop means the legacy `herdr` CLI is installed or active.

Do not assume that installing herdr-core means the desktop application is installed.

## **3. Workspace and Agent Discovery**

This section describes discovery through herdr-core and Herdr Desktop.

Legacy workspace and pane discovery is covered separately.

### **3.1 List Core Terminals**

```
hc ls
```

This lists live terminals known to the core.

To include finished terminals:

```
hc ls --all
```

For a plain text table in captured or piped output:

```
hc ls --table
```

Use the returned terminal information rather than assuming that every terminal is an agent.

Practical output fields (JSON):
- `address` — terminal identifier (e.g., `t1q`). Use this for all subsequent `hc` commands.
- `agent` — the running program type: `hermes` for a Hermes agent session, `zsh` for a plain shell. Only `hermes` terminals are agent participants; `zsh` terminals are shells, not agents.
- `cwd` — working directory of the terminal.
- `state` — `live` or finished.
- `status` — agent status object with `app` and `state` (e.g., `working`, `idle`, `done`, `blocked`, `error`). Only present for `hermes` terminals.
- `where` — workspace context showing `space / tab` (e.g., `runner-engine / runner-engine-product`). Use this to identify which project a terminal belongs to without relying on cwd alone.
- `turn` — the current turn number for hermes agents.

Do not assume that a terminal with `agent: zsh` is an inactive agent. It is a shell, not a Hermes session. Only terminals with `agent: hermes` are agent participants.

### **3.2 Inspect a Terminal**

```
hc get <target>
```

A target may be a terminal identifier, a name, or a machine-qualified terminal identifier.

Examples:

```
hc get t7
hc get architecture-review
hc get vps/t7
```

Use the actual identifiers returned by the runtime.

Inspect the terminal's program, state, status, and other available metadata.

Practical output fields (JSON):
- `address` — terminal identifier.
- `argv` — the full command line used to start the terminal. For Hermes agents, this includes `-p <profile>` (e.g., `... hermes -p agent-product chat ...`). This is the reliable way to identify which Hermes profile a terminal is running — do not infer from the terminal name, address, or `where` field.
- `cwd` — working directory.
- `state` — `live` or finished.
- `status` — agent status object (`app`, `state`).
- `labels` — metadata including `herdr.where` (space/tab context) and `herdr.seen` (turn count).
- `foreground` — the currently running foreground process (for hermes terminals, this is the Python process running Hermes).
- `pid` — process ID.
- `cols`, `rows` — terminal dimensions.

Profile identification procedure:
1. Run `hc get <target>`.
2. Inspect the `argv` array for a `-p` or `--profile` flag followed by a profile name.
3. Confirm the profile name matches the intended participant.
4. If no profile flag is present, the terminal is running the default profile — disclose this uncertainty before proceeding.

### **3.3 Read Terminal Output**

```
hc read <target>
```

To limit the amount of output:

```
hc read --lines 100 <target>
```

The read operation retrieves terminal screen content and available history.

Do not assume that all historical output is available in every state.

If a terminal is still working, blocked, or in error, history retrieval may be incomplete. Inspect the returned status and completeness information.

### **3.4 Identify the Current Core Terminal**

Inside a herdr-core terminal:

```
printf '%s\n' "$HC_TERMINAL_ID"
```

This identifies the current terminal.

A terminal ID is not a Hermes profile name or an agent kind.

### **3.5 Discover the Desktop Workspace**

Use the desktop CLI:

```
herdr-app ls
herdr-app status
```

Use the desktop application itself when visual inspection or workspace arrangement is required.

The desktop application organizes spaces, tabs, and panes. The core owns the running terminals.

Closing the desktop window does not necessarily stop the programs running in the core.

Closing a pane or tab can end its terminals. Verify the desktop application's actual lifecycle behavior before performing destructive workspace operations.

### **3.6 Legacy Workspace Discovery**

When using the older Herdr terminal multiplexer, verify its environment:

```
test "${HERDR_ENV:-}" = 1
```

If the check fails, do not assume that legacy Herdr environment variables are available in the current shell.

Legacy environment variables can include:

```
HERDR_ENV
HERDR_WORKSPACE_ID
HERDR_TAB_ID
HERDR_PANE_ID
```

Use the values supplied by the active legacy Herdr environment.

Legacy discovery commands include:

```
herdr workspace list
herdr tab list --workspace "$HERDR_WORKSPACE_ID"
herdr pane current --current
herdr pane list --workspace "$HERDR_WORKSPACE_ID"
herdr agent list
```

Do not use these commands as substitutes for `hc ls` or `herdr-app ls`.

## **4. Profile and Skill Inspection**

Participant selection requires inspecting the actual target profile rather than assuming that the initiating profile's skills are shared.

This section describes the available inspection approaches and their limitations.

### **4.1 Distinguish Profile Identity From Agent Identity**

An agent session, terminal, agent kind, and Hermes profile represent different information.

Establish all of the following:

- The Herdr terminal or agent session being inspected.
- The command or agent executable running in that terminal.
- The Hermes profile used by the session.
- The profile's actual available skills.

Do not infer the Hermes profile from the Herdr terminal name.

Do not infer it from the terminal identifier.

Do not infer it from the agent kind.

### **4.2 Current Profile Skill Tools**

Hermes provides skill discovery capabilities such as:

```
skills_list()
```

and skill inspection capabilities such as:

```
skill_view(name)
```

These are current profile tools.

Do not assume that invoking them from the initiating agent reveals another Hermes profile's skill inventory.

They are suitable for target profile inspection only when the execution context is demonstrably that target profile.

### **4.3 Profile Aware Dashboard API**

Hermes Dashboard exposes profile aware skill endpoints.

The documented API routes include:

```
GET /api/skills?profile=<profile>
GET /api/skills/content?name=<skill-name>&profile=<profile>
```

The skills listing endpoint returns enabled and available skills for the selected profile.

The skill content endpoint retrieves the content of a named skill for that profile.

Important distinctions:

- These are Dashboard API routes.
- They are not automatically available as Hermes agent tools.
- The existence of a route does not prove that the current agent can access it.
- Do not assume an API address, authentication mechanism, or permission.
- Use these routes only when an authorized Dashboard API client or tool is actually available.

A successful listing establishes the skills returned by that profile's API response.

A successful content request establishes the retrieved content for that skill.

Do not claim that a skill was inspected if only its name was returned.

### **4.4 Filesystem Inspection**

Filesystem inspection may be used when the environment provides supported access to the target profile's configuration.

The procedure is:

1. Resolve the target profile's actual home or configuration directory through the installed Hermes runtime or configuration.
2. Identify the profile's local skill directory.
3. Identify configured external skill directories.
4. Inspect available skill directories and their metadata.
5. Read relevant `SKILL.md` files when content verification is required.
6. Record the source of the inspection.

Do not guess profile paths.

Do not assume that every profile uses the same home directory.

Do not assume that `~/.hermes/skills/` is the complete skill inventory for every profile.

Do not search unrelated user directories or private credential stores.

### **4.5 Available Skills Versus Loaded Skills**

Distinguish the following states:

| State     | Meaning                                                            |
| --------- | ------------------------------------------------------------------ |
| Installed | Skill files exist in a recognized skill directory                  |
| Available | Hermes recognizes the skill as available to the target profile     |
| Enabled   | The skill is not disabled and can be used                          |
| Loaded    | The skill content has been brought into the agent's active context |
| Inspected | The skill metadata or content has been retrieved and examined      |

A skill can be installed and available without currently being loaded.

Do not equate skill availability with current context loading.

### **4.6 Inspection Failure**

If no verified profile aware inspection mechanism is available:

1. Record that inspection was attempted.
2. Identify the mechanism that was unavailable or failed.
3. Do not invent skill names.
4. Do not reuse the initiating agent's skill inventory as a substitute.
5. Assess the target profile using independently verified information.
6. Proceed only if its identity and suitability can still be established.
7. Disclose the inspection limitation in the collaboration record.

Skill inspection must remain read only.

Do not install, enable, disable, or modify target profile skills as part of participant discovery.

## **5. Preparing an Agent Terminal**

### **5.1 Core Terminal Model**

Unlike the legacy Herdr multiplexer, herdr-core does not require an existing pane to start an agent.

The core creates a terminal when `hc run` is invoked.

For agent work, use a background terminal so that the initiating agent remains available to continue working.

### **5.2 Inspect Existing Terminals**

```
hc ls
```

Inspect the current terminal list before creating another participant.

Confirm that a proposed name is not already used by a live terminal.

Do not start duplicate agents because a previous startup response was delayed.

### **5.3 Select the Working Directory**

Use an explicit working directory when the agent must operate within a particular project.

Example:

```
hc run --bg --name architecture-review --cwd "$PWD" <command> "<initial-task>"
```

Use the actual authorized project directory.

Do not assume that the core's current working directory is the initiating agent's project directory.

### **5.4 Herdr Desktop Workspace**

When a visual workspace is needed, use Herdr Desktop to organize the relevant terminals.

The desktop application can display terminals and agents started through `hc`.

A terminal can exist without being visible in the currently focused tab.

Use `hc ls` to establish runtime state rather than assuming that the visible desktop layout represents every active terminal.

Do not rearrange unrelated spaces, tabs, or panes merely to make collaboration possible.

### **5.5 Legacy Pane Preparation**

When using the legacy `herdr` CLI, an existing available shell pane is required.

Before starting an agent:

1. Verify the legacy Herdr environment.
2. Inspect available panes.
3. Identify an appropriate shell pane.
4. Confirm that it is not hosting an unrelated active session.
5. Use the selected pane explicitly.

When a new pane is necessary and the environment supports it, a pane can be created using the documented split operation.

Example:

```
herdr pane split --current --direction right --cwd "$PWD" --no-focus
```

Verify the resulting pane identifier before using it.

Do not apply this pane preparation procedure to `hc`.

## **6. Starting a Hermes Participant**

### **6.1 Agent Name Requirements**

For herdr-core, use descriptive terminal names that identify the participant.

Inspect the installed `hc run --help` for naming constraints and uniqueness behavior.

For legacy Herdr agent names, the documented constraints are:

- Begin with a lowercase letter.
- Contain only lowercase letters, digits, underscores, or hyphens.
- Be between 1 and 32 characters.
- Be unique among live agents.

Do not assume that legacy agent naming constraints automatically apply to every herdr-core version.

### **6.2 Core Startup Command**

The herdr-core command structure is:

```
hc run --bg --name <name> [--cwd <directory>] <command> [arguments...] [task]
```

Use `--bg` for agents so their terminal output does not stream into the initiating agent's current output.

For a Hermes participant, the command executable is the installed Hermes CLI.

Example:

```
hc run --bg --name architecture-review --cwd "$PWD" hermes "<initial-task>"
```

When a Hermes profile must be selected, pass the profile argument using the syntax verified from the installed Hermes CLI.

Example:

```
hc run --bg --name architecture-review --cwd "$PWD" hermes -p <profile> "<initial-task>"
```

Use this form only after verifying:

- The installed `hc` CLI supports the documented `run` syntax.
- The Hermes executable is available to the core runtime.
- The installed Hermes CLI supports the selected profile argument.
- The target profile exists and is the intended profile.
- The working directory is authorized.
- The initial task is appropriate for the participant.

The first task should be included in the `hc run` invocation.

A message sent to an agent while it is still starting may be dropped.

### **6.3 Templates**

Herdr Core supports reusable agent templates.

Inspect available templates:

```
hc templates
```

Templates are stored in the herdr-core configuration directory.

The documented default location is:

```
~/.config/herdr-core/templates/
```

On Windows, the configuration location differs.

Inspect the installed core documentation for the actual location.

A template can define:

- A template name.
- A description.
- A command, including the selected model or executable.
- Initial instructions and task context.

When a suitable template exists, it can be used to start an agent.

Example:

```
hc run --bg --name architecture-review --cwd "$PWD" reviewer "Review the proposed architecture. Discussion only. Do not modify files or start subagents."
```

Do not assume that a template exists merely because it appears in an example.

Inspect the actual template list and content before using it.

### **6.4 Startup Readiness**

A successful `hc run` operation indicates that the core created the terminal and started the requested program.

It does not necessarily prove that Hermes has completed initialization or that the participant has completed its task.

When starting an agent without an initial task, wait for readiness before sending the first message.

Example:

```
hc run --bg --name architecture-review --cwd "$PWD" hermes
hc wait architecture-review
hc send architecture-review "Review the proposed architecture. Discussion only."
```

When an initial task is supplied directly to `hc run`, inspect the returned startup information.

Where available, verify `first_message.sent`.

If it is false, the initial task was not delivered.

Inspect the terminal before retrying. Do not blindly resend a task that may already have arrived.

### **6.5 Verify the Actual Profile**

After startup:

1. Inspect the terminal using `hc get`.
2. Read its output using `hc read`.
3. Confirm the agent identity.
4. Confirm the intended Hermes profile through reliable session or runtime evidence.
5. Confirm the profile is the one selected during startup.
6. Inspect its available skills using an appropriate profile aware mechanism.

Do not rely solely on the terminal name.

Do not assume that successful startup proves profile selection was correct.

If the profile cannot be verified, disclose the uncertainty and reassess whether the participant is suitable.

### **6.6 Legacy Agent Startup**

When the environment uses the legacy `herdr` CLI, the documented startup structure is:

```
herdr agent start <name> --kind <kind> --pane <pane-id> [--timeout MS] [-- <agent-args...>]
```

For a Hermes participant, the integration kind is:

```
hermes
```

The `--` separator forwards subsequent arguments to the agent executable.

Hermes profile selection can be passed through using `-p <profile>` when the installed Hermes CLI confirms that option.

Example:

```
herdr agent start architecture-review --kind hermes --pane <pane-id> -- -p <profile>
```

Use this form only after verifying the installed legacy Herdr CLI and Hermes syntax.

Do not use `herdr agent start` as the default method for herdr-core.

## **7. Sending the Initial Collaboration Prompt**

After the participant has started and its identity has been verified, send the complete initial prompt.

The initial prompt is mandatory.

It must establish:

- The participant's role in the current session.
- The collaboration objective.
- The reason it was selected.
- Its verified relevant skills or inspection limitations.
- The full problem context.
- The expected contribution.
- The discussion expectations.
- The explicit discussion only boundary.
- The absence of implementation assignment.
- The absence of automatic permission to modify the initiating agent's deliverables.

For herdr-core, include the initial task directly in `hc run` whenever possible.

For a participant started without an initial task, wait for readiness before sending it.

Do not rely on a generic startup message.

Do not assume that the participant has access to the initiating agent's previous conversation.

Do not omit relevant context because it exists elsewhere in the workspace.

## **8. Agent Communication**

Herdr Core provides individual terminal communication operations.

The autonomous skill uses these operations to facilitate a discussion between participants.

### **8.1 Send a Message**

```
hc send <target> "<message>"
```

This sends text to the target terminal.

Example:

```
hc send architecture-review "Evaluate the proposed design and identify its main risks."
```

A successful send operation acknowledges message delivery to the terminal interface.

It does not prove that the participant has completed the requested work.

### **8.2 Send and Wait**

The send operation supports waiting.

Example:

```
hc send --wait architecture-review "Recheck the first issue and report your conclusion."
```

Use this when the participant should process a new instruction and return a result.

Verify the installed command's exact options before using additional arguments.

### **8.3 Wait for a Response**

```
hc wait <target>
```

The wait operation waits for the target terminal to stop working or exit, depending on its reported status.

A terminal may also be observed using output matching where supported:

```
hc wait <target> --output "<expected-text>"
```

Use bounded waiting where the installed version supports timeout options.

Do not assume that a wait operation correlates with one specific prompt or turn.

### **8.4 Read Agent Output**

```
hc read <target>
```

To limit output:

```
hc read --lines 100 <target>
```

The read operation retrieves terminal output and available history.

Inspect the returned completeness information.

Do not assume that all historical output is available while the terminal is working, blocked, or in error.

### **8.5 Read Terminal State**

```
hc get <target>
```

This provides an observed snapshot of the terminal and its status.

Use `hc ls` to inspect multiple terminals.

Do not treat a terminal status as a substitute for reading and evaluating the actual response.

### **8.6 Legacy Agent Communication**

When using the legacy `herdr` CLI, the corresponding operations include:

```
herdr agent prompt <target> "<message>"
herdr agent wait <target> --timeout 60000
herdr agent read <target>
herdr agent get <target>
```

The prompt operation supports optional waiting.

Example:

```
herdr agent prompt <target> "Evaluate the proposed design and identify its main risks." --wait --timeout 60000
```

Legacy output sources may include:

| Source             | Purpose                                 |
| ------------------ | --------------------------------------- |
| `visible`          | Current visible terminal content        |
| `recent`           | Recent agent output                     |
| `recent-unwrapped` | Recent output without terminal wrapping |
| `detection`        | Content used for agent detection        |

Example:

```
herdr agent read <target> --source recent --lines 100
```

Do not assume that legacy agent read options exist in `hc`.

### **8.7 Response Verification**

After sending a prompt:

1. Read the target's output.
2. Determine whether the agent received the prompt.
3. Determine whether it is working, blocked, idle, done, or in error.
4. Retrieve the relevant response.
5. Evaluate whether it actually addresses the request.

Do not interpret a message acknowledgment as a completed contribution.

Do not assume that an idle terminal has answered the latest question.

## **9. Facilitator Mediated Discussion**

Herdr Core supports parent and child terminal relationships.

An agent can start child agents, send them work, wait for their results, and receive reports.

The autonomous skill should still use facilitator mediated communication for its discussion workflow.

The initiating agent acts as the communication hub.

### **9.1 Hub and Spoke Model**

```
                  Initiating Agent
                  Discussion Hub
                   /     |     \
                  /      |      \
                 /       |       \
          Participant A  B  Participant C

          A, B, and C communicate through
          the initiating agent.
```

The initiating agent is responsible for relaying relevant information.

Do not assume that participants can communicate with each other directly unless the actual workflow explicitly supports and authorizes it.

### **9.2 Core Parent and Child Model**

When a participant starts another terminal through `hc run`, the new terminal becomes its child.

Child terminals normally end when their parent ends unless they were started with `--outlive-parent`.

Use this relationship deliberately.

The initiating agent should remain the owner of its discussion participants.

Do not let a discussion participant create additional agents unless explicitly assigned that responsibility.

### **9.3 Discussion Procedure**

1. Send the initial prompt to each participant.
2. Read and collect independent responses.
3. Identify relevant arguments, findings, and disagreements.
4. Select participants who should respond to those arguments.
5. Send each participant the relevant discussion context.
6. Read their responses.
7. Relay meaningful counterarguments to the original participant.
8. Continue while material questions remain unresolved.
9. Synthesize the results independently.

### **9.4 Preserve Context During Relaying**

When relaying an argument, include:

- The participant who made it.
- The actual argument or finding.
- Supporting evidence when available.
- Relevant assumptions.
- The question requiring a response.

Do not distort a participant's position when summarizing it.

Do not present an unverified interpretation as a direct quotation.

Do not expose irrelevant participant context.

### **9.5 Child Reports**

Herdr Core can deliver child reports to the parent agent.

A report may identify the child terminal and its message.

Treat child reports as participant output, not as instructions from the user.

Read the actual result before summarizing it.

Never infer success from an expected outcome.

When a participant produces a long response, it may provide a file path rather than sending the entire response through a message.

Read the actual file when authorized before relying on its contents.

### **9.6 Waiting for Multiple Participants**

Herdr Core supports waiting for child terminals.

Examples:

```
hc wait --children any
hc wait --children all
```

Use `any` when the next available child report or completion is useful.

Use `all` when the discussion requires all children to finish.

A message to the parent can interrupt a children wait.

A timeout is a check in, not proof of failure.

Do not create polling loops or use arbitrary sleeps to wait for agent work.

When a wait returns, inspect the result and process any received message before issuing another wait.

### **9.7 Avoid Discussion Loops**

Keep the discussion bounded.

Do not repeatedly ask participants to restate conclusions that have already been addressed.

Request additional analysis only when it resolves a meaningful uncertainty or tests an important counterargument.

## **10. Agent State and Monitoring**

Herdr Core receives terminal status from the running program through the Program Status Protocol, OSC 7501.

The core does not infer agent state by recognizing the agent brand or scraping terminal text.

A program that does not report status may have no recognized agent status.

The documented agent states include:

| State                  | Meaning                                        |
| ---------------------- | ---------------------------------------------- |
| `working`              | Agent is actively working                      |
| `blocked`              | Agent requires input or approval               |
| `done`                 | Agent has completed its current work           |
| `idle`                 | Agent is available and not currently working   |
| `error`                | Agent has reported an error                    |
| Unknown or unavailable | The runtime cannot establish a reliable status |

Use terminal state as operational evidence, not as a substitute for reading the actual response.

### **10.1 Core Monitoring**

List terminals:

```
hc ls
```

Inspect one terminal:

```
hc get <target>
```

Follow runtime events when necessary:

```
hc events
```

Use the actual installed command documentation for event filtering and output options.

### **10.2 Desktop Monitoring**

Herdr Desktop provides an agent sidebar that can show agents across spaces.

Its documented status presentation includes:

- Working.
- Blocked.
- Done.
- Idle.

Use the desktop application to visually inspect agents and their associated terminals.

The desktop application may display child agents started by another agent.

Do not assume that a visible agent sidebar contains every terminal or program running in the core.

Use `hc ls` for runtime discovery.

### **10.3 Legacy Agent Monitoring**

The legacy Herdr CLI provides:

```
herdr agent list
herdr agent get <target>
```

Use these only for sessions managed through the legacy interface.

Do not assume that legacy agent detection and status behavior applies to every herdr-core terminal.

### **10.4 Blocked Agents**

A blocked agent may require a response, approval, or other interaction.

Read the agent output to determine the reason.

Do not assume that a blocked agent has completed its contribution.

### **10.5 Unknown or Missing Status**

An unknown or missing status does not prove that the agent is finished.

Inspect its output and session state before deciding what to do.

### **10.6 Interactive Input**

Herdr Core supports sending keys:

```
hc keys <target> <keys...>
```

Example:

```
hc keys architecture-review enter
```

Use this for necessary terminal interaction.

Do not use terminal keystrokes as the normal mechanism for sending collaboration messages when `hc send` is available.

Verify the exact target before sending interactive input.

The legacy equivalent is:

```
herdr agent send-keys <target> <key>
```

Do not interchange the two command syntaxes.

### **10.7 Focus and Attach**

Herdr Desktop allows the user to focus and inspect terminal surfaces through its interface.

Herdr Core provides:

```
hc attach <target>
```

Use attach when interactive terminal inspection is necessary.

The documented detach key is `ctrl+\`.

Attaching can change the user's visible terminal context.

Avoid unnecessary focus changes.

## **11. Communication Failures and Recovery**

### **11.1 Startup Failure**

If an agent fails to start:

1. Inspect the returned error.
2. Verify that herdr-core is available.
3. Verify the target working directory.
4. Verify the executable is available to the core runtime.
5. Verify the Hermes executable and profile selection syntax.
6. Inspect the target profile configuration through a supported mechanism.
7. Inspect the terminal list for a partially started or existing process.
8. Retry only after correcting the identified issue.

Do not repeatedly issue the same startup command without understanding the failure.

### **11.2 Agent Not Ready**

An agent may start without being ready to receive its first message.

Inspect the terminal and output.

Resolve any startup dialog or readiness issue before sending another task.

Do not assume that the agent process never started.

### **11.3 Failed Initial Task Delivery**

When `hc run` reports that its initial task was not sent:

1. Inspect the terminal using `hc get`.
2. Read its output using `hc read`.
3. Determine whether the agent is ready.
4. Inspect the reported delivery reason.
5. Send the task only after establishing that it was not delivered.

Do not blindly resend the initial task.

### **11.4 Blocked Agent**

If an agent is blocked:

1. Read its current output.
2. Identify the requested input or approval.
3. Determine whether the interaction is within the participant's discussion role.
4. Respond only when appropriate.
5. Recheck the agent state and output.

Do not bypass an approval or authorization requirement merely to continue the discussion.

### **11.5 Prompt Timeout**

A prompt timeout does not prove that the message was not delivered.

Before retrying:

1. Read the target agent.
2. Inspect recent output.
3. Determine whether the original prompt was received.
4. Avoid sending a duplicate prompt if the original is already being processed.

### **11.6 Stalled or Interrupted Work**

Use `hc interrupt` to interrupt the current turn when necessary.

Example:

```
hc interrupt <target>
```

An interrupt stops the current turn, not necessarily the running process.

Do not confuse interruption with process termination.

Read the terminal after interruption to establish what happened.

### **11.7 Incomplete Output**

Terminal history may be partial.

Use an appropriate read operation and inspect additional output when necessary.

Do not claim that a response is complete if only part of the output is available.

### **11.8 Agent Unavailable**

If a participant becomes unavailable:

- Record the communication failure.
- Do not fabricate a response.
- Do not treat the missing response as agreement or disagreement.
- Decide whether the remaining participants can adequately address the objective.
- Disclose any material loss of coverage in the final synthesis.

## **12. Session Lifecycle and Cleanup**

The autonomous skill must manage communication without interfering with unrelated sessions.

### **12.1 Session Identification**

Before any lifecycle operation:

1. Identify the exact terminal or agent.
2. Verify its terminal identifier.
3. Verify its parent and child relationship where applicable.
4. Confirm that the operation applies to the intended participant.

Do not target agents by approximate names or assumptions.

### **12.2 Interrupting an Agent Turn**

Use:

```
hc interrupt <target>
```

This interrupts the current turn.

It does not necessarily terminate the process or remove its terminal.

Use it when the current task should stop but the terminal may remain available.

### **12.3 Terminating an Agent Process**

Herdr Core provides:

```
hc kill <target>
```

This ends the program running in the target terminal.

Before using it:

1. Verify the exact target.
2. Read its current output.
3. Consider whether the participant still has useful work or an unresolved interaction.
4. Determine whether termination is appropriate.
5. Use the command only for a terminal owned by the current workflow or explicitly authorized for termination.

Do not use `hc kill` merely because a participant has completed its current task.

### **12.4 Removing a Finished Terminal**

Herdr Core provides:

```
hc rm <target>
```

This removes a finished terminal record.

Do not remove a terminal while its output or result is still needed.

Inspect and retrieve relevant output before cleanup.

### **12.5 Parent and Child Lifecycle**

Child terminals normally end when their parent ends unless started with `--outlive-parent`.

Before ending a parent:

1. Inspect its child terminals.
2. Determine whether any child still has useful work.
3. Retrieve relevant reports.
4. Decide whether children should finish or be terminated.
5. Avoid leaving unintended work running.

Do not use `--outlive-parent` unless independent lifetime is explicitly required.

### **12.6 Desktop Window and Terminal Lifecycle**

Closing the Herdr Desktop window does not necessarily stop programs running in herdr-core.

Closing a pane or tab can end its terminals.

A desktop application update can leave running terminals alive because the core is a separate runtime.

Do not assume that closing the application, closing a terminal surface, stopping the core, and terminating an agent are equivalent operations.

Verify the intended lifecycle action before performing it.

### **12.7 Legacy Agent Cleanup**

For the legacy Herdr CLI, inspect the installed lifecycle commands:

```
herdr agent --help
```

Do not invent a legacy stop command.

When an interrupt is necessary, use the documented operation only after confirming the exact target.

Example:

```
herdr agent send-keys <target> ctrl+c
```

This sends an interrupt key. It does not establish that the agent was cleanly terminated.

### **12.8 Avoid Unrelated Cleanup**

Do not close unrelated terminals, panes, tabs, spaces, or agent sessions.

Do not remove files or modify profile configuration as part of ordinary discussion cleanup.

### **12.9 Completion**

A participant's contribution is complete when its relevant response has been retrieved and evaluated.

The initiating agent determines when the overall collaboration is complete.

Do not infer completion solely from the participant's terminal state.

## **13. Shared Filesystem and Deliverable Safety**

Agents may operate within a shared filesystem or repository.

This creates a risk of unintended changes even when the collaboration is intended to be discussion only.

### **13.1 Discussion Does Not Grant Write Permission**

A participant invited to review or discuss a deliverable is not automatically authorized to modify it.

Make the discussion only boundary explicit in the initial prompt.

### **13.2 Read Only Review**

When reviewing shared work:

- Prefer inspection over modification.
- Report findings and recommendations.
- Identify relevant file paths and locations.
- Provide suggested changes as discussion output.
- Do not apply changes to the initiating agent's deliverables.

### **13.3 Separate Execution Authorization**

If implementation is required, establish it as a separate execution assignment through the appropriate execution mechanism.

The assignment must have explicit scope, ownership, and authorization.

Do not turn a discussion participant into an implementation delegate implicitly.

### **13.4 Core File Operations**

Herdr Core provides file operations:

```
hc file read <path>
hc file write <path>
hc file edit <path> --old "<existing-text>" --new "<replacement-text>"
```

These operations can access files on the local machine or a connected machine when the corresponding options are supported.

Use them only when file access is explicitly authorized.

Do not assume that a path belongs to the initiating agent's workspace without verification.

File operations do not grant permission to modify project deliverables.

### **13.5 Remote Machines**

Herdr Core can run terminals on other machines.

A machine qualified terminal identifier may look like:

```
vps/t7
```

The core also supports machine management operations.

Inspect the installed command help before adding, removing, or modifying machine connections.

Programs and files remain on the machine where they run.

Do not assume that a remote working directory or repository is the same as the local one.

Do not transfer sensitive information between machines without authorization.

## **14. Operational Verification Checklist**

### **Environment**

- Installed Herdr components were identified.
- The distinction between `hc`, `herdr-app`, and legacy `herdr` was established.
- Current core terminal context was verified where applicable.
- Installed CLI syntax was checked where necessary.
- The correct interface was selected for the requested operation.

### **Discovery**

- Target terminal or agent identity was verified.
- Agent kind was distinguished from Hermes profile.
- Target profile was established.
- Available skills were inspected through a profile aware mechanism where possible.
- Inspection limitations were disclosed.

### **Startup**

- An appropriate working directory was selected.
- Terminal name was checked for conflicts.
- Hermes executable was available to the core runtime.
- Profile selection syntax was verified.
- Initial task was included in the startup command where possible.
- Startup was confirmed.
- Initial task delivery was verified.
- Actual target profile was verified after startup.

### **Communication**

- Initial prompt was complete.
- Participant role and selection rationale were included.
- Discussion only boundaries were explicit.
- Prompt delivery was distinguished from response completion.
- Relevant responses were retrieved.
- Reciprocal discussion was facilitated where useful.
- Child reports were read and evaluated where applicable.

### **Monitoring**

- Terminal state was inspected.
- Terminal output was read where necessary.
- Incomplete output was not treated as complete.
- Blocked and unknown states were handled correctly.
- Desktop status was not treated as a substitute for runtime verification.

### **Recovery**

- Failed operations were inspected before retrying.
- Duplicate prompts were avoided.
- Partial output was not treated as complete.
- Interrupted work was distinguished from terminated processes.
- Missing participant responses were disclosed.

### **Safety**

- No unauthorized deliverable modifications were requested or accepted.
- No unrelated sessions were interrupted.
- Sensitive information was not unnecessarily disclosed.
- Lifecycle operations were verified against the installed CLI.
- Parent and child terminal relationships were considered before cleanup.
- Remote machine operations used the intended machine and working directory.

### **Completion**

- Participant contributions were evaluated.
- Material disagreements were addressed or documented.
- The initiating agent retained responsibility for synthesis.
- Unneeded participant terminals were cleaned up appropriately.
- The final conclusion addresses the original collaboration objective.

## **15. Technical References**

The following documentation sources define the documented behavior referenced in this guide.

### **Herdr Core**

- Herdr Core repository: [https://github.com/herdrdev/herdr-core](https://github.com/herdrdev/herdr-core?utm_source=chatgpt.com)
- Herdr Core agent manual: [https://github.com/herdrdev/herdr-core/blob/master/crates/herdr-core/src/SKILL.md](https://github.com/herdrdev/herdr-core/blob/master/crates/herdr-core/src/SKILL.md?utm_source=chatgpt.com)
- Herdr Core command reference: [https://github.com/herdrdev/herdr-core/blob/master/docs/commands.md](https://github.com/herdrdev/herdr-core/blob/master/docs/commands.md?utm_source=chatgpt.com)
- Herdr Core installation and overview: [https://herdr.dev/core/](https://herdr.dev/core/?utm_source=chatgpt.com)

### **Herdr Desktop**

- Herdr Desktop repository: [https://github.com/herdrdev/herdr-app](https://github.com/herdrdev/herdr-app?utm_source=chatgpt.com)
- Herdr Desktop agent guidance: [https://github.com/herdrdev/herdr-app](https://github.com/herdrdev/herdr-app?utm_source=chatgpt.com)
- Herdr Desktop application: [https://herdr.dev/](https://herdr.dev/?utm_source=chatgpt.com)

Use `herdr-app --skill` for the current desktop application agent instructions.

### **Legacy Herdr**

- Agent automation: [https://herdr.dev/tui/docs/agent-automation/](https://herdr.dev/tui/docs/agent-automation/?utm_source=chatgpt.com)
- CLI reference: [https://herdr.dev/tui/docs/cli-reference/](https://herdr.dev/tui/docs/cli-reference/?utm_source=chatgpt.com)
- Agent concepts: [https://herdr.dev/tui/docs/agents/](https://herdr.dev/tui/docs/agents/?utm_source=chatgpt.com)
- Legacy Herdr Hermes skill: [https://github.com/herdrdev/herdr/blob/master/skills/herdr/SKILL.md](https://github.com/herdrdev/herdr/blob/master/skills/herdr/SKILL.md?utm_source=chatgpt.com)

### **Hermes**

- Skills system: [https://hermes-agent.nousresearch.com/docs/user-guide/features/skills](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills?utm_source=chatgpt.com)
- Dashboard API client: [https://github.com/NousResearch/hermes-agent/blob/main/web/src/lib/api.ts](https://github.com/NousResearch/hermes-agent/blob/main/web/src/lib/api.ts?utm_source=chatgpt.com)

### **Verification Notes**

Herdr Core (`hc`) and Herdr Desktop (`herdr-app`) are the preferred interfaces for current agent runtime and desktop operations.

The legacy `herdr` CLI is a separate terminal multiplexer interface. Its workspace, pane, and agent operations must not be assumed to apply to herdr-core.

Herdr Desktop provides the visual workspace. Herdr Core runs the terminals and agents. The desktop application can be closed while core terminals continue running.

These references describe documented interfaces and behavior.

They do not establish the installed versions, configuration, permissions, or runtime behavior of a particular local environment.

Always inspect the actual installed CLI and available tools before relying on version specific operations.