# Covers Stop physical LAB checklist

Validated baseline: `v1.0.0-rc.2`, promoted unchanged functionally to `v1.0.0`. Integrator validation reported on 2026-12-15.

| ID | Test | Expected result | Result |
|---|---|---|---|
| STOP01 | Open, then immediately Stop | Motion stops without resuming | PASS — integrator reported |
| STOP02 | Close, then immediately Stop | Motion stops without resuming | PASS — integrator reported |
| STOP03 | Open all, then Stop all | Every eligible cover stops | PASS — integrator reported |
| STOP04 | Close all, then Stop all | Every eligible cover stops | PASS — integrator reported |
| STOP05 | Motion and Stop by area | Only eligible covers in the area stop | PASS — integrator reported |
| STOP06 | Motion and Stop by floor | Only eligible covers on the floor stop | PASS — integrator reported |
| STOP07 | Repeated Stop | No duplicate-error loop or resumed motion | PASS — integrator reported |
| STOP08 | Observe after command completion | No late Open/Close resumes movement | PASS — integrator reported |
| STOP09 | Repeat with non-admin user | Commands permitted by HA work; failures remain explicit | PASS — integrator reported |
| STOP10 | New Open or Close after completed Stop | New legitimate movement starts | PASS — integrator reported |
| STOP11 | Observe compensation versus new movement | Compensating Stop completes before controls accept the new motion and does not interrupt it | PASS — integrator reported |

STOP01–STOP11 were approved by the integrator on 2026-12-15.
