# Covers Stop validation / Validação Covers Stop

Baseline: commit `ce1e4168744f5f937c3b1a75cb14ab28e949d3eb`, blob `c9af60c964c338f324e7c61c7330d5041e37c219`.

The baseline disables every command while `_busy` or `_dirty`, so Stop is unreachable during a slow Open/Close and a registry refresh. RC.1 isolates the fix in this repository. Synthetic mocks cover slow success, failure, consecutive Stop rejection, availability targeting and refresh. Physical validation is pending; no devices were activated by CI.
