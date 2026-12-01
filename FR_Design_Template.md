## Table of Contents

1. **[Feature Overview](#1-feature-overview)** — Provides a concise explanation of the feature and its boundaries.
   - **[1.1 Feature Purpose and Behavior](#11-feature-purpose-and-behavior)** — Explains what the feature does, why it exists, its main inputs, processing purpose, and expected output.
   - **[1.2 Feature Scope and Limitations](#12-feature-scope-and-limitations)** — Defines what is included, what is excluded, and the important functional or platform limitations.

2. **[Feature Design](#2-feature-design)** — Describes feature enablement and the system/runtime architecture.
   - **[2.1 Flags Required to Enable the Feature](#21-flags-required-to-enable-the-feature)** — Lists build flags, NVM gates, runtime gates, dependencies, and required values.
   - **[2.2 Feature System-Level Architecture](#22-feature-system-level-architecture)** — Shows all system inputs, major internal blocks, outputs, consumers, and feedback paths.
   - **[2.3 Feature Module-Level Architecture](#23-feature-module-level-architecture)** — Describes the feature lifecycle through three activity stages.
     - **[2.3.1 Boot Sequence Activity Stage](#231-boot-sequence-activity-stage)** — Shows initialization, hardcoded/default values, NVM loading, and global/data-structure population.
     - **[2.3.2 External Input-Based Activity Stage](#232-external-input-based-activity-stage)** — Shows command/message validation, processing, state updates, and resulting actions.
     - **[2.3.3 Timer/Scheduler-Based Activity Stage](#233-timerscheduler-based-activity-stage)** — Shows periodic/deferred processing using boot-time and externally updated state.
   - **[2.4 Feature State Diagram](#24-feature-state-diagram)** — Shows feature states, transition events, actions, invalid transitions, and recovery paths.

3. **[Feature Development](#3-feature-development)** — Maps the design to source code and implementation details.
   - **[3.1 Source and Header Files](#31-source-and-header-files)** — Lists relevant `.c` and `.h` files and their roles.
   - **[3.2 Modules and Responsibilities](#32-modules-and-responsibilities)** — Defines each module’s inputs, processing responsibility, and outputs.
   - **[3.3 Data Structures and Globals](#33-data-structures-and-globals)** — Documents initialization, writers, readers, ownership, synchronization, lifetime, and field usage.
   - **[3.4 Entry Points and Triggers](#34-entry-points-and-triggers)** — Maps boot, external input, timer, interrupt, and internal-event triggers to functions.
   - **[3.5 Interfaces](#35-interfaces)** — Documents HCI, OTA, IPC, coexistence, hardware, timer, and callback interfaces.
   - **[3.6 Complete End-to-End Code Flow](#36-complete-end-to-end-code-flow)** — Traces every input and caller into the common processing point, then follows every result to its final consumer.
   - **[3.7 Execution Context and Concurrency](#37-execution-context-and-concurrency)** — Describes task/ISR context, locking, atomicity, races, and timing constraints.

4. **[Feature Debugging](#4-feature-debugging)** — Defines the exact runtime state and enhanced logs used to debug the feature.
   - **[4.1 Global Variables and Related Data Structures](#41-global-variables-and-related-data-structures)** — Lists feature globals and structures to inspect, including important fields, expected values, units, update source, and diagnostic meaning.
   - **[4.2 Enhanced Logs and Log IDs](#42-enhanced-logs-and-log-ids)** — Lists exact log IDs, log names, generating functions, trigger conditions, payload fields, units, and expected interpretation.

5. **[Feature Testing](#5-feature-testing)** — Describes developer-side validation of feature inputs and expected outputs, with a simple example.
   - **[5.1 Feature Test Input](#51-feature-test-input)** — Defines the input provided to the feature, including source, format, values, units, and required setup.
   - **[5.2 Expected Feature Output](#52-expected-feature-output)** — Defines the expected return value, state/data-structure update, event, log, or hardware-facing output.
   - **[5.3 Input-to-Output Test Example](#53-input-to-output-test-example)** — Provides one clear example showing the test input, function or interface used, and expected output.

---

## Mandatory Main Rules

### Simple English Is Mandatory

Every feature document must be easy to understand quickly. This is the first writing rule.

- Use simple English.
- Use short sentences.
- Put one idea in each sentence.
- Use common words when possible.
- Explain every abbreviation the first time it appears.
- Avoid long paragraphs, repeated text, and unnecessary technical words.
- Write so a new developer can understand the main flow in one quick reading.
- Explain a technical symbol in plain English before using it.

## Mandatory Algorithm-First Traceability Rules

Every feature document generated from this template must describe one consistent feature algorithm at three distinct levels. Complete these levels in order; do not mix them.

The feature algorithm must use this order:

1. **Input Modules:** Receive each input. Check, decode, convert, and store accepted values. Reject invalid values.
2. **Main Module:** Read accepted inputs. Apply enable and usage rules. Calculate and publish one feature result.
3. **Output Module:** Read the feature result. Convert it to the consumer format. Apply or deliver it.

These are algorithm stages, not necessarily three source files. One stage can contain several modules. One source module can implement more than one stage. The document must show all three stages. If a stage is not needed, state **Not Applicable** and give a source-supported reason.

1. **Feature Overview — functional algorithm:** Explain the three stages as ordered steps. Use stable step IDs such as `ALG-01`, `ALG-02`, and so on. Group every step under Input Modules, Main Module, or Output Module. Describe behavior only. Do not use source symbols or call flows.
2. **Feature Design — module mapping:** Reuse the same step IDs. Map every step to a design module. Count and list all input classes. Identify the one logical output, or explain why there is more than one. Show `Input Modules → Main Module → Output Module` in Mermaid.
3. **Feature Development — implementation mapping:** Reuse the same three stages and step IDs. Map every step to exact files, functions, data, guards, callers, callees, and final consumers.

The three levels must be traceable without contradiction:

| Algorithm Stage | Algorithm Step ID | Functional Action in §1 | Responsible Module in §2 | Exact Function / State in §3 |
|---|---|---|---|---|
| Input Modules | `ALG-01` | `<receive, check, convert, and store input>` | `<design module>` | `function()` / `global.field` / `path/file.c` |
| Main Module | `ALG-02` | `<combine inputs and calculate one result>` | `<design module>` | `function()` / `global.field` / `path/file.c` |
| Output Module | `ALG-03` | `<deliver or apply the result>` | `<design module>` | `function()` / `global.field` / `path/file.c` |



## [1. Feature Overview](#1-feature-overview)

> **Purpose of this section:** Give the reader a quick and clear understanding of the feature before presenting flags, architecture, source code, or debugging details.
>
> Keep this section functional and concise. Do not include function names, `.c`/`.h` paths, global-variable names, register names, module-to-function call flows, or implementation diagrams here. Those details belong in Sections 2 and 3. Section 1.1 must define the ordered functional algorithm with stable step IDs.

### [1.1 Feature Purpose and Behavior](#11-feature-purpose-and-behavior)

> Explain what the feature does from the system or user point of view. A reader should understand the feature without reading the source code.

Include the following:

- **Feature purpose:** Why the feature exists.
- **Problem solved:** What system, user, protocol, performance, power, coexistence, regulatory, or reliability problem it addresses.
- **Main inputs:** High-level inputs received from the host, peer device, NVM, another processor, hardware, timer, or another firmware module.
- **Input classes:** Count and name the distinct high-level input classes without referring to source-code symbols.
- **Processing algorithm:** Define ordered steps under Input Modules, Main Module, and Output Module. Input Modules include receipt, checks, rejection, conversion, and storage. Also cover calculation, publication, and final application. Use stable IDs such as `ALG-01` through `ALG-NN`.
- **Expected output:** Identify the one logical feature result. If there are multiple independent outputs, count and explain them.
- **Default or disabled behavior:** What happens before input is received, when optional input is unavailable, or when the feature is disabled.

#### Content to Write

- **Feature purpose:** `<Why is this feature needed?>`
- **Problem solved:** `<What problem does it address?>`
- **Input classes:** `<State the number of input classes and list their high-level sources>`
- **Logical output:** `<State whether there is one logical result or several independent results>`
- **Algorithm structure:**

| Algorithm Stage | Step ID | Functional Action | Behavior and Decision Rule |
|---|---|---|---|
| Input Modules | `ALG-01` | `<receive and prepare inputs>` | `<describe receipt, checks, rejection, conversion, and storage>` |
| Main Module | `ALG-02` | `<calculate the feature result>` | `<describe selection, combination, priority, or formula>` |
| Output Module | `ALG-03` | `<deliver or apply the result>` | `<describe conversion and final application>` |

- **Default or disabled behavior:** `<Describe behavior without input or when disabled>`

#### Writing Example

> The `<feature name>` feature receives `<input>` from `<source>` and uses it to `<main processing behavior>`. The processed result is provided to `<consumer>` as `<output>`. This allows the system to `<problem solved or benefit>`. When the feature is disabled or valid input is unavailable, `<default/fallback behavior>` is used.

### [1.2 Feature Scope and Limitations](#12-feature-scope-and-limitations)

> Define the boundary of the feature document. State what is implemented by this feature, what is handled elsewhere, and which restrictions affect its operation.

Include the following:

- **In scope:** Inputs, processing, outputs, operating modes, and interactions implemented or controlled by this feature.
- **Out of scope:** Related behavior implemented by the host, peer, hardware, calibration layer, another firmware module, or another feature.
- **Functional limitations:** Unsupported inputs, modes, combinations, ranges, roles, or behaviors.
- **Platform limitations:** Target, chipset, chain count, hardware revision, product, or build restrictions.
- **Major dependencies:** Only dependencies needed to understand the feature boundary. Detailed flags and gates belong in Section 2.1.

#### Content to Write

- **In scope:**
  - `<Behavior included in this feature>`
  - `<Inputs and outputs covered by this document>`
- **Out of scope:**
  - `<Related behavior not implemented or explained here>`
  - `<Behavior owned by another component>`
- **Functional limitations:** `<Important unsupported or restricted behavior>`
- **Platform limitations:** `<Target-specific or hardware-specific restrictions>`
- **Major dependencies:** `<Major modules or systems required by the feature>`

#### Writing Example

- **In scope:** Receiving `<input>`, validating it, updating `<feature state>`, and producing `<output>`.
- **Out of scope:** Generation of the source policy by `<external component>` and low-level implementation inside `<other subsystem>`.
- **Functional limitations:** `<mode or combination>` is not supported.
- **Platform limitations:** Availability depends on `<target capability or build configuration>`.
- **Major dependencies:** `<module A>`, `<module B>`, and `<hardware or protocol dependency>`.

---

## [2. Feature Design](#2-feature-design)

> **Purpose of this section:** Help a reader understand how the feature is enabled and how it operates from system input to final output before reading the detailed source-code implementation.
>
> The AI generating the feature document must first inspect the selected target's source code, build configuration, NVM/configuration definitions, interfaces, globals, timers, and consumers. Every diagram must be specific to the feature and supported by source or target evidence.
>
> **Diagram rules:**
>
> - Use Mermaid for every architecture and state diagram.
> - Replace all template placeholders with exact verified names from the selected target branch.
> - Name real design modules, external actors, commands/messages, NVM inputs, and output consumers. Do not show exact source functions, file paths, globals, or registers in Feature Design; those belong in Feature Development.
> - Label every important arrow with the event, command, data, units, or condition it carries.
> - Clearly separate external actors, firmware modules, shared state, scheduler/timer activity, and hardware or downstream consumers.
> - Show both control flow and data flow. Use solid arrows for control flow and dashed arrows for data or feedback, or include a clear legend.
> - Keep diagrams readable: use a left-to-right system view and top-to-bottom activity flows where practical.
> - Do not invent a connection. If a path cannot be verified, label it **Unverified**, **Target-specific**, or **Not found in available source**.
> - If a diagram does not apply, write **Not Applicable — <source-supported reason>**.
> - After each diagram, add a short explanation of how to read it and identify the most important input-to-output path.
> - Show **fan-in** explicitly when multiple inputs or modules converge on the Main Module; never hide them behind one generic input arrow.
> - Show **fan-out** explicitly from the Main Module through the Output Module to each verified final system or hardware consumer.
> - The high-level fan-in/fan-out paths in Feature Design must match the source-level paths in Feature Development §3.6.

### [2.1 Flags Required to Enable the Feature](#21-flags-required-to-enable-the-feature)

> Identify everything required to compile and activate the feature on the selected target. Do not assume that a common default means the target enables the feature. Resolve the final target value whenever evidence is available.

| Flag / Gate | Type | Defined In / Source | Target Value / Required Value | Depends On | Code or Behavior Enabled | Disabled / Invalid Behavior |
|---|---|---|---|---|---|---|
| `PROD_<FEATURE>_FEATURE` | Build macro | `path/feature_flags.h` | `<resolved value>` | `PROD_<DEPENDENCY>_FEATURE` | `<files/APIs/commands/timers>` | `<compiled out/stub/unsupported>` |
| `CFG_SYS_<FEATURE>_ENABLE` | NVM / runtime gate | `<tag/global/function>` | `<value, range, default>` | `<capability/state>` | `<runtime behavior>` | `<fallback behavior>` |

Document:

- The primary feature macro and all dependent build macros.
- NVM enable fields, runtime mode gates, capability checks, and dependency-ready checks.
- The exact file where each flag/gate is defined and the function where it is checked.
- The resolved value for each documented target.
- Invalid flag combinations and precedence when build, NVM, runtime, and hardware gates disagree.
- What source, interface, timer, state, or behavior disappears or changes when disabled.

### [2.2 Feature System-Level Architecture](#22-feature-system-level-architecture)

> Create one high-level system-context diagram that lets a new reader understand the complete feature in under a minute. It must explicitly state the number of high-level input classes and logical outputs, show where every important input originates, and map the §1.1 algorithm step IDs to the major responsible modules and final output consumer. Keep this diagram at module level; do not use exact function names here.

The diagram must show the three stages in order:

- **Input Modules:** Show one branch for every input class. Each branch receives, checks, converts, and stores its input.
- **Main Module:** Show the common point where valid input paths meet and one result is calculated.
- **Output Module:** Show how the result is converted, delivered, or applied.

It must also show:

- **External inputs:** Host commands, peer protocol messages, IPC/coexistence messages, NVM/configuration, hardware signals, interrupts, and internal events that actually apply.
- **System boundary:** Clearly identify what belongs to this feature and what is external.
- **Major internal blocks:** Use module or subsystem names, not function calls. Label processing nodes or arrows with the applicable §1.1 algorithm step IDs, and clearly identify the central block where multiple input paths converge.
- **Feature state:** Show important conceptual state only when needed to understand the design. Exact globals and structures belong in Feature Development.
- **Outputs:** Show the complete module-level path from the Main Module through the Output Module to events, messages, calculated values, decisions, dependent subsystems, or hardware.
- **Consumers:** Name the module, subsystem, host, peer, or hardware path that uses each output.
- **Feedback:** Show hardware/status feedback or closed-loop behavior when present.
- **Interfaces and units:** Label arrows with the exact interface and key data units or encoding.

> The following Mermaid diagram is a structure guide. The generated feature document must remove non-applicable actors and replace every generic label with feature-specific names.

```mermaid FR_Design_Template.md
flowchart LR
    HOST[Host / Application] -->|HCI / command| SYSTEM
    PEER[Remote peer] -->|OTA protocol| SYSTEM
    IPC[Modem / WLAN / other processor] -->|IPC / coexistence| SYSTEM
    NVM[(NVM / build configuration)] --> SYSTEM
    HW[Hardware / interrupts / telemetry] --> SYSTEM

        subgraph SYSTEM[Feature System Boundary]
                INPUT[Input Modules]
        MAIN[Main Module]
        OUTPUT[Output Module]
        INPUT --> MAIN --> OUTPUT
    end

    OUTPUT -->|Events / status| HOST
    OUTPUT -->|Protocol output| PEER
    OUTPUT -->|Configuration / indication| IPC
    OUTPUT -->|Control value| FINAL[Hardware or dependent subsystem]
    FINAL -. feedback .-> INPUT
```

| Direction | Input Class / Logical Output | Producer / Consumer | Interface | Responsible Design Module | Units / Encoding | Algorithm Step IDs | Purpose |
|---|---|---|---|---|---|---|---|
| Input | `<input class>` | `<actor>` | HCI / OTA / IPC / HW | `<module name>` | `<units>` | `ALG-01`–`ALG-03` | `<purpose>` |
| Output | `<one logical result>` | `<consumer>` | `<internal/HW/event>` | `<module name>` | `<units>` | `ALG-07`–`ALG-08` | `<purpose>` |

#### Required Algorithm-Step-to-Module Mapping

| Algorithm Stage | Step ID | Functional Action from §1.1 | Responsible Module | Module Input | Module Output / Handoff |
|---|---|---|---|---|---|
| Input Modules | `ALG-01` | `<same meaning as overview>` | `<module>` | `<external input>` | `<accepted prepared input>` |
| Main Module | `ALG-02` | `<same meaning as overview>` | `<module>` | `<all accepted inputs>` | `<one feature result>` |
| Output Module | `ALG-03` | `<same meaning as overview>` | `<module>` | `<feature result>` | `<final consumer value or action>` |

### [2.3 Feature Module-Level Architecture](#23-feature-module-level-architecture)

> Describe the feature lifecycle with three separate activity diagrams. Together they must tell one continuous story: **boot initialization → external state update → timer/scheduler consumption → final output**. Reuse the §1.1 algorithm step IDs in all applicable nodes and map each action to a design module. Use consistent module and state names so readers can follow the same algorithm across stages.
>
> Each activity node in Feature Design must show the responsible **module**, the algorithm step ID, and the decision condition. Do not show exact function names, file paths, globals, registers, or source-level context here. Map those details to the same step IDs in Feature Development.

#### [2.3.1 Boot Sequence Activity Stage](#231-boot-sequence-activity-stage)

> Show how the feature becomes ready after boot or reset. Start from the boot/reset event and end when the feature is ready. Keep this subsection at module level. The diagram and table must identify:
>
> - Boot/reset event and module order.
> - The three algorithm stages that run during boot.
> - The responsible design modules.
> - The source category of each initial value: hardcoded, build-time, NVM, default table, retained state, or hardware.
> - Validation, conversion, fallback, and error behavior.
> - Whether a timer or scheduled job is needed.
> - The point at which the output is ready for its consumer.
>
> Put exact initialization functions, globals, fields, tags, and execution contexts in Feature Development.

```mermaid FR_Design_Template.md
flowchart TD
    RESET[Boot or reset] --> INPUT[Input Modules - ALG-01]
    CONST[Hardcoded and build-time values] --> INPUT
    NVM[NVM or product configuration] --> INPUT
        INPUT --> VALID{Input valid?}
    VALID -->|No| DEFAULT[Reject or use fallback]
    VALID -->|Yes| MAIN[Main Module - ALG-02]
    DEFAULT --> MAIN
    MAIN --> OUTPUT[Output Module - ALG-03]
    OUTPUT --> READY[Feature output ready]
```

| Algorithm Stage / Step | Responsible Module | Initial-Value Source | Validation / Conversion | Fallback | Module Output / Handoff |
|---|---|---|---|---|---|
| Input Modules / `ALG-01` | `<module>` | NVM / hardcoded / default / retained / hardware | `<module-level behavior>` | `<fallback>` | `<handoff>` |

#### [2.3.2 External Input-Based Activity Stage](#232-external-input-based-activity-stage)

> Show how each real asynchronous input changes feature behavior after boot. Create separate branches when input flows differ. Keep this subsection at module level. The diagram and table must identify:
>
> - External producer, interface, command/message/event, and Input Module.
> - Input Module validation, rejection, conversion, and update behavior.
> - Main Module where all accepted input paths join.
> - Output Module and final consumer.
> - Whether a new input replaces, merges with, or is compared with earlier inputs.
> - Any timer start, restart, or stop effect at module level.
>
> Put exact handlers, globals, fields, locks, task/ISR contexts, and call paths in Feature Development.

```mermaid FR_Design_Template.md
flowchart LR
        SOURCE[External producer] --> INPUT[Input Module - ALG-01]
    INPUT --> VALID{Input valid?}
    VALID -->|No| ERROR[Reject or use fallback]
    VALID -->|Yes| STORE[Convert and store input]
    STORE --> MAIN[Main Module - ALG-02]
    MAIN --> RESULT[Calculate and publish result]
    RESULT --> OUTPUT[Output Module]
    OUTPUT --> FINAL[Final consumer]
```

| Input / Interface | Producer | Input Module | Validation and Conversion | Update Rule | Main Module | Output Module / Consumer |
|---|---|---|---|---|---|---|
| `<command/message>` | `<host/peer/HW>` | `<module>` | Length / range / state / units | Replace / merge / minimum / maximum | `<module>` | `<module / consumer>` |

#### [2.3.3 Timer/Scheduler-Based Activity Stage](#233-timerscheduler-based-activity-stage)

> Show how periodic, delayed, or scheduled processing consumes boot-initialized and externally updated state to produce the feature output. If the feature has multiple timers/jobs with different purposes, document each separately. The diagram and accompanying table must identify:
>
> - Timer/scheduler name, owner, creation point, duration/frequency, time base, and execution context.
> - Start, restart, stop, cancellation, sleep/wake, and reset conditions.
> - Callback/event dispatch path and worker/task handoff.
> - Boot-populated and externally updated globals/data structures read during processing.
> - Calculations, aging, filtering, timeout, retry, state transition, arbitration, and hardware application.
> - Globals/data structures written by the scheduled activity and their consumers.
> - Missed-expiry, delayed-callback, rollover, concurrent-update, and stale-data handling.
> - Feedback loop from output/hardware activity into the next scheduled evaluation, when applicable.

```mermaid FR_Design_Template.md
flowchart TD
    BOOT[Boot configuration] --> INPUT
    UPDATE[Runtime input] --> INPUT
    TIMER[Timer or scheduler event] --> INPUT[Input Module]
        INPUT --> MAIN[Main Module]
    MAIN --> OUTPUT[Output Module]
    OUTPUT --> CONSUMER[Final consumer]
    MAIN --> AGAIN{Run again?}
    AGAIN -->|Yes| TIMER
    AGAIN -->|No| STOP[Stop or wait]
```

| Timer / Job | Created / Started By | Period / Time Base | Callback / Context | Boot State Read | Runtime State Read | State Written | Reschedule / Stop Rule |
|---|---|---|---|---|---|---|---|
| `FEATURE_TIMER` | `feature_init()` / `handler()` | `<N ms>` | `timer_handler()` / callback or task | `g_config` | `g_runtime_input` | `g_derived_output` | |

**Cross-stage consistency requirements:**

- Use identical design-module and algorithm-stage names in all three diagrams. Exact globals belong in Feature Development.
- Mark each value source as **Hardcoded**, **Build-time**, **NVM**, **External runtime input**, **Hardware**, or **Derived**.
- Show precedence or arbitration when multiple sources influence one effective value.
- Show units and conversions at the exact boundary where they occur.
- Ensure every final output shown here has a verified consumer in §2.2 and later in Feature Development.

### [2.4 Feature State Diagram](#24-feature-state-diagram)

> Create a Mermaid state diagram only when the implementation has meaningful persistent states or modes. Derive states from actual enums, state variables, mode fields, or clearly enforced conditions; do not invent states only to fill the diagram.

The state diagram must show:

- Initial state after boot/reset.
- Enable, disable, ready, active, waiting, sleep, error, or recovery states that actually exist.
- Event or condition causing each transition.
- Important action performed during the transition.
- Invalid or rejected transitions and their resulting behavior.
- Reset, disconnect, timeout, dependency-loss, and sleep/wake transitions when applicable.
- The exact variable or structure field that stores the state.

```mermaid FR_Design_Template.md
stateDiagram-v2
    [*] --> Disabled: reset
    Disabled --> Initializing: enable condition
    Initializing --> Ready: initialization succeeds
    Initializing --> Error: validation fails
    Ready --> Active: valid input / start event
    Active --> Ready: processing completes
    Active --> Suspended: sleep or dependency unavailable
    Suspended --> Active: wake or dependency restored
    Error --> Initializing: recovery or reset
    Ready --> Disabled: disable condition
```

> Replace this generic example with source-derived states and transitions. If the feature is stateless, write **Not Applicable — the feature recomputes output without retaining a state machine**, or provide the correct source-supported reason.

| Current State | Event / Condition | Next State | Transition Action | State Variable / Field | Invalid / Error Behavior |
|---|---|---|---|---|---|
| `<state>` | `<event/condition>` | `<state>` | `<function/action>` | `<global.field>` | `<reject/fallback>` |

---

## [3. Feature Development](#3-feature-development)

> **Purpose of this section:** Explain the complete source-code implementation from every feature input to every verified final output. A developer must be able to locate the code, follow all incoming paths, identify the common processing point, understand state changes, and find every final consumer without searching the repository again.
>
> The AI generating this section must trace the code in three connected parts:
>
> 1. **Fan-in:** Find every caller, trigger, interface, callback, timer, interrupt, and module that can reach the feature. Follow each path through parsing, validation, dispatch, context handoff, and state updates.
> 2. **Central processing:** Identify the function—or ordered set of functions—where the paths converge and inputs are combined, prioritized, transformed, calculated, or applied.
> 3. **Fan-out:** Starting at the central processing point, follow every result through state writes, return values, responses, events, callbacks, queues, timers, downstream APIs, hardware abstraction, and the final consumer.
>
> **Mandatory source-tracing rules:**
>
> - Use repository-relative paths and exact symbols from the selected target branch.
> - Verify direct callers and callees; do not infer calls from similar names.
> - Include conditional-compilation guards and target-specific implementations that alter the path.
> - Distinguish direct calls, function-pointer calls, callback registration, dispatch tables, event/queue delivery, shared-state handoffs, and hardware side effects.
> - For callbacks or function pointers, show both the registration/mapping point and resolved target function.
> - For shared-state handoffs, name the writer, exact field, later reader, and continuation of the flow.
> - Mark every task, ISR, callback, worker, processor, or core boundary.
> - Do not stop at **state updated**, **event sent**, or an intermediate wrapper. Continue to the actual consumer and externally meaningful or hardware-facing output.
> - If the final consumer is outside available source, stop at the last verified boundary and label the remaining path **Not verified in available source**.
> - Keep all symbols, state names, inputs, outputs, and consumers consistent with Feature Design §2.

### [3.1 Source and Header Files](#31-source-and-header-files)

> List every file needed to follow the full input-to-output path—not only the file containing the central function. Include input/dispatch, core logic, state definition, timer/scheduler, output consumer, and hardware-abstraction files when applicable.

| File | Type | Module / Layer | Role in Complete Flow | Important Symbols | Build Guard / Target Condition |
|---|---|---|---|---|---|
| `path/input.c` | `.c` | Interface / dispatch | Receives and validates an input path | `input_handler()` | `<guard>` |
| `path/feature.c` | `.c` | Core processing | Common convergence and processing point | `feature_process()` | `PROD_<FEATURE>_FEATURE` |
| `path/feature.h` | `.h` | API / state definition | Declares APIs, types, and constants | `FEATURE_STATE` | |
| `path/output.c` | `.c` | Consumer / hardware | Consumes result and produces final output | `apply_output()` | `<target condition>` |

### [3.2 Modules and Responsibilities](#32-modules-and-responsibilities)

> List modules in flow order. Clearly identify input producers, parsers/dispatchers, the common processing owner, state owner, and every output consumer. Every row must identify the §1.1 algorithm step or steps implemented by that module.

| Algorithm Stage | Module | File(s) | Algorithm Step IDs | Inputs / Callers | Processing Responsibility | Outputs / Callees | Final Consumer |
|---|---|---|---|---|---|---|---|
| Input Modules | `<input module>` | `path/input.c` | `ALG-01` | `<source>` | `<receive/validate/decode/convert/store>` | `feature_process()` | |
| Main Module | `<main module>` | `path/feature.c` | `ALG-02` | `<all accepted inputs>` | `<combine/arbitrate/calculate one result>` | `<result state/API>` | |
| Output Module | `<output module>` | `path/output.c` | `ALG-03` | `<feature result>` | `<convert/apply/program>` | `<HW/event/peer>` | `<final consumer>` |

#### Required Algorithm-Step-to-Function Mapping

| Algorithm Stage | Step ID | Functional Action from §1.1 | Design Module from §2 | Exact Function(s) | File(s) | State Read / Written | Implementation Result |
|---|---|---|---|---|---|---|---|
| Input Modules | `ALG-01` | `<unchanged algorithm meaning>` | `<module>` | `function()` | `path/file.c` | `global.field` | `<result>` |

### [3.3 Data Structures and Globals](#33-data-structures-and-globals)

> Document every structure/global carrying data between input handlers, central processing, and final consumers. A state write is not the end of a flow: identify the later reader and the output it produces.

| Variable / Type | Defined In | Owner / Lifetime | Initialization Source | Writers and Fields Written | Readers and Fields Read | Synchronization | Transformation / Units | Role in Complete Flow |
|---|---|---|---|---|---|---|---|---|
| `g_feature_state` / `FEATURE_STATE` | `path/feature.c/.h` | Static / boot-to-reset | NVM / zero-init / external / derived | `input_handler()` → `.input`; `feature_process()` → `.output` | `feature_process()` reads `.input`; `apply_output()` reads `.output` | Lock / atomic / task-owned | `<input units>` → `<output units>` | Carries input to processing and result to consumer |

For each structure/global, document:

- Significant fields, types, units, valid ranges, enum meanings, array indexes, and invalid sentinels.
- Initialization source, initialized value, validation, and fallback.
- Every relevant writer, field written, and write condition.
- Every relevant reader, field read, and reason for reading it.
- Copying, caching, conversion, accumulation, filtering, and derivation.
- Ownership, allocation, lifetime, reset/cleanup, and sleep retention.
- Synchronization across tasks, callbacks, ISRs, workers, and hardware contexts.
- Relationships through handles, indexes, pointers, parent/child objects, or lookup tables.

### [3.4 Entry Points and Triggers](#34-entry-points-and-triggers)

> Enumerate every independent path that starts or continues feature processing. Keep different commands, messages, modules, timers, and interrupts as separate rows even when they converge on the same function.

| Trigger / Input | Source / Interface | First Entry Function | Parser / Validation / Dispatch Chain | Execution Context | State Written | Common Function Reached | Error / Reject Path |
|---|---|---|---|---|---|---|---|
| Boot | System init | `feature_init()` | `<init chain>` | Boot task | `g_feature_state` | `feature_process()` / Not yet | `<fallback>` |
| `<command/message>` | Host / peer / IPC | `input_entry()` | `parse()` → `validate()` → `dispatch()` | Task / ISR | `g_feature_state.input` | `feature_process()` | `<status/log>` |
| `<timer expiry>` | Scheduler | `timer_callback()` | `<dispatch/worker handoff>` | Callback / worker | `<field>` | `feature_process()` | `<stop/retry>` |

### [3.5 Interfaces](#35-interfaces)

> Document only interfaces participating in the verified flow. For each one, connect the external input to its source-level entry path and connect its result to the final output path. Include direction, payload fields, units, validation, errors, and execution context.

| Interface Type | Command / Message / Event / Signal | Direction | Producer | Entry or Sending Function | Payload / Units | Validation / Error | Common Processing / Final Consumer |
|---|---|---|---|---|---|---|---|
| HCI / Host | `<opcode/event>` | In / Out | `<host/controller>` | `handler()` | `<fields>` | `<checks/status>` | `feature_process()` / `<consumer>` |
| OTA / Protocol | `<PDU/opcode>` | Rx / Tx | `<peer>` | `pdu_handler()` | `<fields>` | `<reject/timeout>` | `<common/final path>` |
| IPC / Coexistence | `<message/signal>` | In / Out | `<processor>` | `ipc_handler()` | `<fields>` | `<checks>` | `<common/final path>` |
| Hardware | `<IRQ/register/GPIO/DMA>` | In / Out | `<HW/module>` | `isr_or_apply()` | `<encoding>` | `<fault behavior>` | `<common/final path>` |
| Timer / Callback | `<timer/callback>` | Internal | `<owner>` | `timer_handler()` | `<context/data>` | `<cancel/stale>` | `<common/final path>` |

> For a non-applicable interface, write **Not Applicable — <source-supported reason>**.

### [3.6 Complete End-to-End Code Flow](#36-complete-end-to-end-code-flow)

> **This is the key Feature Development subsection.** Produce one primary Mermaid diagram under these three headings: **Input Modules → Main Module → Output Module**. Show all input paths into the Main Module. Then show the result path through the Output Module to the final consumer.

The primary diagram must reuse every applicable §1.1 algorithm step ID and include:

1. **All input origins:** Every host command, OTA/IPC message, NVM value, hardware event, timer, interrupt, internal event, and caller that affects the feature.
2. **All entry paths:** First entry functions, parsing, validation, dispatch, callback resolution, and context handoffs.
3. **State transfer:** Exact globals/structures and fields written or read, with units and conversions.
4. **Common convergence point:** Exact function/module where paths join. If convergence occurs through stored state rather than a direct call, show the writers and later common reader.
5. **Central decisions:** Feature gates, state checks, precedence, arbitration, calculations, filtering, fallback, and errors.
6. **Complete fan-out:** State writes, return values, responses, events, logs, timer actions, queue messages, callbacks, downstream APIs, and hardware paths.
7. **Final output:** Exact final consumer and the value, event, protocol output, or hardware effect it receives.
8. **Execution boundaries:** Task, ISR, callback, worker, processor, and core changes.
9. **Conditional paths:** Build guards, runtime gates, target checks, unsupported branches, and unavailable dependencies.

```mermaid FR_Design_Template.md
flowchart LR
    INPUT_A[Input A source] --> ENTRY_A[input_a_entry]
    ENTRY_A --> VALID_A{validate_a}
    VALID_A -->|Invalid| ERROR_A[Return status / log]
    VALID_A -->|Valid| STATE_A[(g_feature_state.input_a)]

    INPUT_B[Input B source] --> ENTRY_B[input_b_entry]
    ENTRY_B --> VALID_B{validate_b}
    VALID_B -->|Invalid| ERROR_B[Reject / fallback]
    VALID_B -->|Valid| STATE_B[(g_feature_state.input_b)]

    TIMER[Timer / internal event] --> CALLBACK[timer_callback]
    CALLBACK --> WORKER[Task / worker handoff]

    STATE_A -. data .-> COMMON[feature_process]
    STATE_B -. data .-> COMMON
    WORKER --> COMMON

    COMMON --> GATE{Feature / state gate}
    GATE -->|Disabled or invalid| FALLBACK[Fallback output]
    GATE -->|Enabled| CALC[Arbitrate / calculate / transform]
    CALC --> RESULT[(g_feature_state.output)]

    RESULT -. data .-> CONSUMER[output_consumer]
    CONSUMER --> FINAL[Hardware / host / peer / subsystem output]
    CALC --> RESPONSE[Response / event]
    CALC --> TIMER_ACTION[Start / restart / stop timer]
    CALC --> LOG[Enhanced log]
```

> Replace all generic nodes with verified symbols. Remove non-applicable branches. Draw direct calls as direct calls. For shared-state communication, show the writer and later reader instead of inventing a direct call.

#### [3.6.1 Input Modules](#361-input-modules)

| Input / Trigger | Source | Entry Function | Intermediate Call / Dispatch Chain | State Passed or Written | Common Function | Gate / Validation |
|---|---|---|---|---|---|---|
| `<input>` | `<producer>` | `entry()` | `parse()` → `dispatch()` | `g_state.field` | `feature_process()` | `<condition>` |

#### [3.6.2 Main Module](#362-main-module)

| Function | File | Called By / Reached From | State / Parameters Read | Decision / Calculation | State / Result Written | Error / Fallback |
|---|---|---|---|---|---|---|
| `feature_process()` | `path/feature.c` | `<all paths>` | `<inputs>` | `<precedence/formula/algorithm>` | `<result>` | `<behavior>` |

#### [3.6.3 Output Module and Final Consumer Mapping](#363-output-module-and-final-consumer-mapping)

| Central Result | First Callee / Reader | Downstream Call or Data Chain | Conversion / Units | Final Consumer | Final Output / Side Effect | Evidence Boundary |
|---|---|---|---|---|---|---|
| `g_state.output` | `output_consumer()` | `convert()` → `apply()` | `<units>` | `<HW/host/peer/module>` | `<register/event/value>` | `<verified boundary>` |

#### [3.6.4 Flow Explanation](#364-flow-explanation)

Explain the diagram in algorithm-step order. For every `ALG-NN` defined in §1.1, state:

1. The exact function(s) and file(s) implementing the step.
2. The parameters or state read and written.
3. The validation, conversion, calculation, precedence, or fallback performed.
4. The next step, handoff, or final consumer.

Also identify disabled, invalid, missing, stale, or conflicting input behavior and mark target-specific or unverified links.

### [3.7 Execution Context and Concurrency](#37-execution-context-and-concurrency)

> Explain how the full fan-in/fan-out flow remains correct when inputs arrive from different contexts while state or outputs are being consumed.

- **Processor/core:** `<where each stage executes>`
- **Task, ISR, callback, and worker contexts:** `<map functions to contexts>`
- **Context handoffs:** `<queue/event/callback/shared-memory mechanism>`
- **Priority and deadline:** `<timing requirements>`
- **Re-entrancy:** `<functions that can overlap>`
- **Shared-state protection:** `<lock/critical section/atomic/task ownership>`
- **Atomicity requirements:** `<fields/updates that must remain consistent>`
- **Race scenarios:** `<simultaneous inputs, input-vs-timer, reset-vs-callback, reader-vs-writer>`
- **Race prevention:** `<source-supported protection>`
- **Stale-data handling:** `<valid bit/version/timestamp/timeout>`
- **Sleep/wake and reset interaction:** `<cancel/restore/reinitialize behavior>`

| Writer Context | Reader Context | Shared State | Protection / Handoff | Ordering Guarantee | Risk if Violated |
|---|---|---|---|---|---|
| `<task/ISR>` | `<worker/HW path>` | `g_state.field` | `<lock/queue/atomic>` | `<guarantee>` | `<risk>` |

---

## [4. Feature Debugging](#4-feature-debugging)

> **Purpose of this section:** Identify the exact runtime variables, related data structures, and enhanced log IDs a developer needs to observe the feature flow. Keep this section limited to feature state and enhanced logs; do not add general troubleshooting scenarios or unrelated resource analysis.
>
> The AI must derive every item from source code in the selected target branch. Use exact variable, type, field, function, file, macro, and log ID names. Do not invent expected values or log payload meanings.

### [4.1 Global Variables and Related Data Structures](#41-global-variables-and-related-data-structures)

> List only globals and structures that are useful for observing the feature's input, processing state, derived result, and final-output handoff. Keep the order aligned with the end-to-end flow in §3.6.

For every debug item, document:

- Exact global variable and type name.
- Repository-relative definition file and important declaration header.
- Important structure fields; do not dump unrelated fields.
- Value source: boot default, build value, NVM, external input, hardware, or derived result.
- Initial/default value and expected runtime value or range.
- Units, encoding, enum meaning, bit meaning, array index, and invalid sentinel.
- Exact writer functions and the condition under which the value changes.
- Exact reader/consumer functions and how the value affects feature output.
- Execution context and synchronization needed for a reliable observation.
- Diagnostic meaning: what normal, disabled, invalid, stale, or unexpected values indicate.

| Global / Structure and Type | File | Important Field | Value Source | Initial / Expected Value | Units / Encoding | Writers / Update Condition | Readers / Effect on Output | Debug Meaning |
|---|---|---|---|---|---|---|---|---|
| `g_feature_state` / `FEATURE_STATE` | `path/feature.c` | `.input` | External input | `<default/range>` | `<units>` | `input_handler()` / `<condition>` | `feature_process()` / `<effect>` | `<interpretation>` |
| `g_feature_state` / `FEATURE_STATE` | `path/feature.c` | `.output` | Derived | `<default/range>` | `<units>` | `feature_process()` / `<condition>` | `apply_output()` / `<final effect>` | `<interpretation>` |

**Required three-stage flow summary:**

**Input Modules:** `<input global.field>` → **Main Module:** `<processing function>` → `<derived global.field>` → **Output Module:** `<final reader/consumer>`

> If no persistent global or structure exists, write **Not Applicable — feature data is local to `<function/path>`**, then identify the local parameter or return value used to observe the flow.

### [4.2 Enhanced Logs and Log IDs](#42-enhanced-logs-and-log-ids)

> List the enhanced logs required to confirm the important stages of the feature: input received, validation result, central processing decision, state/result update, and final-output handoff. Use exact existing log IDs when available. Clearly separate existing logs from proposed logs.

For every log, document:

- Exact log ID and symbolic log name.
- Whether the log is **Existing** or **Proposed enhancement**.
- Repository-relative file and generating function.
- Exact trigger condition and execution context.
- Payload field order, type, units, encoding, and enum/bit interpretation.
- Related global/structure fields at the logging point.
- Expected value or relationship between fields; do not fabricate measured values.
- What stage of the §3.6 flow the log confirms.
- Rate/volume concern and any compile-time or runtime log gate.

| Log ID / Name | Status | File / Function | Trigger / Context | Payload Fields in Order | Units / Encoding | Related State | Expected Interpretation | Flow Stage / Gate |
|---|---|---|---|---|---|---|---|---|
| `LOG_ID_<FEATURE>_INPUT` | Existing / Proposed | `path/file.c :: input_handler()` | `<valid input>` / task | `<field1>, <field2>` | `<units>` | `g_feature_state.input` | Confirms accepted feature input | Fan-in / `<log gate>` |
| `LOG_ID_<FEATURE>_RESULT` | Existing / Proposed | `path/file.c :: feature_process()` | `<result changes>` / worker | `<input>, <decision>, <result>` | `<units>` | `g_feature_state.output` | Confirms processing and derived result | Central processing |
| `LOG_ID_<FEATURE>_APPLY` | Existing / Proposed | `path/file.c :: apply_output()` | `<output applied>` / task | `<result>, <consumer status>` | `<units>` | `g_feature_state.output` | Confirms final-output handoff | Fan-out |

**Minimum useful enhanced-log sequence:**

1. **Input log:** Records the accepted input and source.
2. **Processing log:** Records the significant inputs, selected branch/decision, and derived result.
3. **Output log:** Records the value delivered to the final verified consumer and its status, when available.

> Do not assign a real-looking numeric log ID to a proposed log. Use `TBD` or `PROPOSED_<NAME>` until an ID is allocated. If no enhanced logs exist and no new logs are requested, write **Not Applicable — no feature-specific enhanced log IDs found in the available source**.

---

## [5. Feature Testing](#5-feature-testing)

> **Purpose of this section:** Give a developer one clear and reproducible way to provide a feature input and verify the corresponding expected output. Keep this section limited to input, expected output, and a simple input-to-output example; do not add a full test plan, stress matrix, or regression suite.
>
> The AI must derive the test method from the verified interfaces and source flow in §§3.4–3.6. Use real commands, functions, fields, units, and outputs when available. Do not claim that a test was executed unless execution evidence is provided.

### [5.1 Feature Test Input](#51-feature-test-input)

> Define exactly what the developer must provide to activate one meaningful feature path. Prefer the simplest controllable input that reaches the central processing function and produces an observable output.

Document:

- **Input purpose:** What feature behavior this input exercises.
- **Input source:** Host tool, HCI command, OTA message, IPC message, function call, NVM field, timer trigger, simulated hardware event, or test hook.
- **Entry interface/function:** Exact command/opcode/message/function and source file.
- **Prerequisites:** Required feature flags, NVM/runtime enable state, initialization, connection/state, target, and dependent module readiness.
- **Input format:** Field names in wire/function order, data types, sizes, endianness, enum/bit definitions, and encoding.
- **Input value:** Concrete value used by the example, with units and valid range.
- **Injection steps:** Minimum ordered steps needed to provide the input.
- **Acceptance at entry:** Immediate return/status/event or state update proving that the input was accepted.

| Input Name | Source / Interface | Entry Function | Prerequisites | Format / Fields | Example Value | Units / Encoding | Valid Range | Immediate Acceptance Evidence |
|---|---|---|---|---|---|---|---|---|
| `<feature input>` | `<HCI/IPC/function/NVM/HW>` | `input_handler()` | `<flags/state/setup>` | `<field order and types>` | `<value>` | `<units/encoding>` | `<range>` | `<status/event/global update>` |

> If no external input exists, use the real internal trigger or initialization value and state **Internal-only input — exercised through `<function/timer/test hook>`**.

### [5.2 Expected Feature Output](#52-expected-feature-output)

> Define the exact output expected from the input in §5.1. Follow the verified flow through central processing to the final observable consumer. Do not stop at an intermediate state update unless that state is the feature's actual final output.

Document:

- **Central processing result:** Calculation, branch, state transition, or selected value expected for the input.
- **State/data update:** Exact global/structure field and expected value, when applicable.
- **Return or status:** Function return, HCI status, response, event, or protocol result.
- **Final consumer:** Exact module, function, host, peer, subsystem, or hardware path receiving the result.
- **Final observable output:** Register value, callback parameter, event field, transmitted message, applied limit/configuration, or other visible effect.
- **Units and tolerance:** Exact units, encoding, allowed tolerance, rounding, saturation, or sentinel behavior.
- **Evidence:** Existing/proposed log ID, watched state, event capture, protocol trace, callback observation, or register read used to verify the output.

| Algorithm Stage | Source Function / State | Expected Value or Behavior | Units / Encoding / Tolerance | Final Consumer | Verification Evidence |
|---|---|---|---|---|---|
| Input Modules | `input_entry()` / `g_state.input` | `<received, checked, and prepared value>` | `<encoding/units>` | Main Module | `<status/trace/log/watch>` |
| Main Module | `feature_process()` / `g_state.output` | `<calculated result>` | `<units/tolerance>` | Output Module | `<log/watch>` |
| Output Module | `apply_output()` | `<event/register/message/effect>` | `<encoding>` | `<HW/host/peer/module>` | `<trace/readback/log>` |

> If the final consumer cannot be verified in available source, report the last verified output boundary and write **Final consumer not verified in available source**.

### [5.3 Input-to-Output Test Example](#53-input-to-output-test-example)

> Provide at least one simple developer example that connects a concrete input to a concrete expected output using the exact source path documented in §3.6. Keep it short enough to execute without interpreting the rest of the document.

#### Example Information

- **Behavior under test:** `<feature behavior>`
- **Target/build:** `<target and relevant feature flag value>`
- **Initial state:** `<required state and important initial globals>`
- **Input method:** `<command/message/function/test hook>`
- **Input value:** `<concrete value with units>`
- **Expected processing path:** `entry()` → `validate()` → `feature_process()` → `apply_output()`
- **Expected state change:** `<global.field: old value → new value>`
- **Expected final output:** `<exact result with units/encoding>`
- **Verification evidence:** `<log ID, event, watch value, callback, trace, or register>`

#### Example Steps and Results

| Step | Developer Action / Input | Expected Internal Result | Expected Final Output | Verification |
|---|---|---|---|---|
| 1 | Enable/configure `<feature>` | Feature is ready; `<state>` has `<value>` | No output yet / `<default output>` | `<watch/log>` |
| 2 | Send/call `<input>` with `<value>` | `g_state.input` updates and `feature_process()` produces `<result>` | `<consumer>` receives `<output>` | `<status/log/event>` |
| 3 | Read/capture `<evidence>` | Stored/calculated value matches expectation | Applied/returned value is `<value>` | Pass if `<clear condition>` |

#### Pass Condition

The example passes when:

1. The input is accepted by the documented entry path.
2. The expected input and derived state fields contain the documented values.
3. The central processing decision matches the source-defined rule.
4. The verified final consumer receives or applies the expected output.
5. The selected state/log/event/trace evidence is consistent with the same input-to-output flow.

> If source evidence supports an expected result but no executable setup is available, label the example **Source-derived example — execution not performed**.

---

## Completion Rules

- Keep exactly the five top-level sections: Feature Overview, Feature Design, Feature Development, Feature Debugging, and Feature Testing.
- Use simple English throughout. Prefer short sentences, familiar words, and one idea per sentence.
- If a subsection does not apply, write **Not Applicable — <source-supported reason>** rather than silently deleting it.
- Use repository-relative `.c` and `.h` paths and exact function, type, global, macro, timer, command, event, log, register, and NVM names.
- Include units, encoding, valid ranges, sentinel values, conversions, and tolerances for numeric data.
- Feature Overview §1.1 must define a function-name-free, ordered algorithm with stable step IDs, the three required algorithm stages, the input-class count, and the logical-output count.
- Feature Design must show `Input Modules → Main Module → Output Module`. Include flags, a system diagram, applicable lifecycle stages, a state diagram or stateless reason, and a complete step-to-module map.
- Feature Development must map the same three stages and steps to exact functions and state. Trace the flow to the last verified consumer.
- Before completion, verify that every algorithm step ID defined in §1.1 appears in both the §2 module mapping and §3 implementation mapping.
- Feature Debugging must contain only relevant globals/related structures and enhanced logs/log IDs, aligned with the §3.6 flow.
- Feature Testing must contain a reproducible feature input, its exact expected output, and at least one clear input-to-output example.
- Clearly distinguish verified existing behavior from proposed instrumentation and source-derived, unexecuted examples.
- Do not claim measured values, test execution, or an enforcement/consumer path without source, log, binary, trace, or target evidence.