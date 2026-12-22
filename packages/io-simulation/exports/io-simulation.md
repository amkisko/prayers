## IO simulation

When a product depends on external device or service IO, provide a simulator that implements the same protocol. Connect the production adapter to the simulator. Use vendor test controls instead when they cover the required inputs and faults. A request-response library without an external process to simulate needs no control panel.

- Let the operator adjust position, time, amount, device state and faults while using the product.
- Describe the simulated process, transmitted values and displayed state separately. For example, a device can report an earlier position after the simulated position changes.
- Support fault injection for unavailable or slow responses, valid but incorrect values, stale data, changed protocol semantics, partitions, clock offsets, resets, stalled updates, drift, duplicate commands, commands received after timeout, replay on reconnect, conflicting authorities and outdated displays.

Use `finite-state-machines` for state transitions, `engineering-audit` for boundary checks and `preferred-stack` for accessible controls. Follow `minimal-implementation` for calibration on real hardware.
