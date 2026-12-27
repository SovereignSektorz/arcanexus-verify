# ArcaneXus — Verifiable Local-First Execution & Simulation

- **Live Verification Portal:** https://SovereignSektorz.github.io/arcanexus-verify/
- **GitHub Action Release:** [SovereignSektorz/anx-hashchain-verify@v1.0.0](https://github.com/SovereignSektorz/anx-hashchain-verify)
- **Latest Verified Chain Head:** `6d1388bf2aa72d7c9000e5b6cab0d0e6144ef84ee5c7d6f6762eeee5672bf95e` (9 entries, exported `2026-12-27T08:45:31Z`)

## CI/CD Usage (anx-hashchain-verify)

```yaml
steps:
  - uses: actions/checkout@v4
  - name: Verify Execution Ledger
    uses: SovereignSektorz/anx-hashchain-verify@v1.0.0
    with:
      ledger_path: ./truth/satellite-ledger.jsonl
      fail_on_open_gate: 'true'
```

## Overview
- **ArcaneXus:** Custom Linux environment built for local control, privacy, and tamper-evident execution logs.
- **MorningStar:** Local AI routing and verification engine operating inside ArcaneXus.
- **Hydro-Pneumatic Hyper Vortex Nexus Recycler (HP-HVNR):** Pre-build physics simulation and fluid-energy recovery engineering model paired with Edge Telemetry Devices.
