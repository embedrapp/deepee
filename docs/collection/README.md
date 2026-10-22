# What to collect for a DeepEE task

Collect a small, real engineering problem that an agent can solve from the supplied starter files. The task must have a clear deliverable and an offline pass/fail check. Use the examples below as patterns; collaborators do not need to reproduce these exact tasks.

## Firmware

**Example:** An ESP32-S2 I²C bus needs a recovery policy after repeated failed transactions ([existing example](../../tasks/firmware/deepee-fw-001/prompt.md)).

Collect:

- A primary source such as a datasheet, vendor reference, or public issue that states the behavior and operating context.
- A minimal PlatformIO project for a specific board and target, with the public header/API and integration code already present.
- The one or few source files the agent should implement, with precise inputs, outputs, boundary cases, and files it must preserve.
- Native behavioral tests owned by the verifier and a target build check. Include known-good code and intentional failing variants for validation.

The submission should be ordinary source files. State exactly which files are editable and what successful behavior means.

## Code repair

**Example:** A periodic scheduler fails when a 32-bit tick counter wraps ([existing example](../../tasks/repair/deepee-repair-001/prompt.md)).

Collect:

- A real bug report, specification, or documented API contract that explains the expected behavior.
- A small, compilable C starter with the defect present and a protected public header or API.
- Reproduction cases, especially the edge condition that exposes the bug and normal cases that must continue to work.
- Verifier-owned native tests, a known-good fix, and intentional failing variants.

Keep the task focused on repairing behavior through the existing API. Describe the observed failure and the required result without giving away the fix.

## Schematics

**Example:** Design an MCP9808 temperature-sensor breakout with a fixed connector, address straps, and I²C pull-ups ([existing example](../../tasks/schematic-design/deepee-sch-002/prompt.md)).

Collect:

- A primary datasheet or other authoritative circuit reference, plus attribution and license details for any reused design files.
- A KiCad 10 schematic starter or a blank project with the needed symbol libraries available.
- An explicit contract for required references, part values, footprints, pin-to-net connections, and connector pinout. State which design choices remain open.
- A required `.kicad_sch` output, fresh exported netlist check, and KiCad ERC gate. Include a known-good schematic and mutants that violate individual requirements.

Use electrical requirements that can be checked from the native schematic. Avoid requiring a particular drawing layout when several layouts are valid.

## PCB

**Example:** Finish routing an nRF24L01 adapter board while preserving its component and connector contract ([existing example](../../tasks/pcb/deepee-pcb-001/prompt.md)).

Collect:

- A primary component or board reference, with attribution and license details for any reused PCB files.
- A KiCad 10 board starter with the required footprints and enough context to place or route the design.
- An explicit contract for board outline, layers, footprints, pad nets, named nets, and measurable physical limits such as minimum track width or clearance.
- A required `.kicad_pcb` output, checks for complete connectivity and the declared physical limits, and a clean KiCad DRC gate. Include a known-good board and mutants that fail individual requirements.

Leave placement and routing choices open unless a physical constraint is essential and measurable.

## Package and hand-off

For each collected task, return:

```text
tasks/<suite>/<task-id>/
  manifest.yaml
  prompt.md
  expected_artifacts.yaml
  SOURCE.md
  starter/
  verifier/                 # if verifier-owned test files are needed
```

Keep the known-good solution and adequacy mutants private from the agent's starter. In the hand-off, include the source links, any third-party license, exact verification commands and results, and a short explanation of why each failing variant is rejected. Every critical requirement in `manifest.yaml` must appear in the prompt and have a corresponding check. See [task schema](../TASK_SCHEMA.md) and [contribution rules](../../CONTRIBUTING.md).
