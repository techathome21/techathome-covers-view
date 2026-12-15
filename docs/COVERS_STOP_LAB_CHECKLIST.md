# Covers Stop physical LAB checklist

Release under test: `v1.0.0-rc.2`. Record Home Assistant/frontend/HACS versions, device, user role, entity IDs under test and timestamps. Use controlled equipment and keep physical safety controls available.

| ID | Test | Expected result | Result |
|---|---|---|---|
| STOP01 | Open, then immediately Stop | Motion stops without resuming | Pending |
| STOP02 | Close, then immediately Stop | Motion stops without resuming | Pending |
| STOP03 | Open all, then Stop all | Every eligible cover stops | Pending |
| STOP04 | Close all, then Stop all | Every eligible cover stops | Pending |
| STOP05 | Motion and Stop by area | Only eligible covers in the area stop | Pending |
| STOP06 | Motion and Stop by floor | Only eligible covers on the floor stop | Pending |
| STOP07 | Repeated Stop | No duplicate-error loop or resumed motion | Pending |
| STOP08 | Observe after command completion | No late Open/Close resumes movement | Pending |
| STOP09 | Repeat with non-admin user | Commands permitted by HA work; failures remain explicit | Pending |
| STOP10 | New Open or Close after completed Stop | New legitimate movement starts | Pending |
| STOP11 | Observe compensation versus new movement | Compensating Stop completes before controls accept the new motion and does not interrupt it | Pending |

Do not promote Covers View to stable until STOP01–STOP11 are approved by the integrator.
