# Covers Stop validation / Validação Covers Stop

Baseline: commit `ce1e4168744f5f937c3b1a75cb14ab28e949d3eb`, blob `c9af60c964c338f324e7c61c7330d5041e37c219`.

The baseline disabled every command while `_busy` or `_dirty`, so Stop was unreachable during a slow Open/Close and a registry refresh. The isolated fix keeps Stop reachable and adds compensation. Synthetic mocks cover slow success, failure, consecutive Stop rejection, availability targeting, refresh and a legitimate new command after compensation. CI activated no devices; the integrator separately reported STOP01–STOP11 physical validation as PASS on 2026-12-15.
