# hodix design notes

These design notes explain why hodix keeps its half count report sorted, small and free of runtime dependencies.

Goal: half count for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- ISO 4217 codes change when currencies are redenominated, so this case is handled explicitly.
