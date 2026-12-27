# AICS205 Student Assessment
## AI-Assisted Cybersecurity Assessment in a Controlled Virtual Environment

This repository organises the scope, original experiment outputs, review records and final report for the AICS205 assessment. All testing must remain within the explicitly authorised fictional training laboratory.

### Objectives
- Configure an isolated virtual environment and key-based SSH access.
- Establish an authorised SSH tunnel.
- Run and evaluate an AI-assisted triage model using a holdout dataset.
- Compare AI suggestions with human decisions.
- Run bounded baseline checks and manually verify selected observations.
- Apply documented hardening and compare regression results.
- Preserve evidence and report limitations accurately.

### Repository map
- `scope/`: authorisation, scope boundaries and network diagram.
- `evidence/`: original JSON/CSV outputs and screenshots.
- `findings/`: findings register and AI review log.
- `report/`: final PDF report.
- `references/`: cited sources.

### Reproduction overview
1. Read `scope/authorisation.md` and confirm the permitted targets and test window.
2. Review `scope/network_diagram.png`; configure only the lab systems described in the approved scope.
3. Configure key-based SSH and the approved tunnel. Do not commit private keys or tokens.
4. Record environment date/time, service mode and relevant configuration.
5. Run the model and preserve its output in `evidence/ai_triage.json`.
6. Review holdout performance and record human decisions in `findings/ai_review_log.csv`.
7. Run the bounded baseline procedure and preserve outputs and input data.
8. Manually verify at least two candidate observations and update `findings/findings_register.csv`.
9. Apply documented hardening, repeat the same bounded checks and preserve hardened outputs.
10. Compare results, discuss limitations and save the final report as `report/AICS205_Final_Report.pdf`.

### Evidence integrity
Keep original experiment outputs unchanged. If redaction is required, retain the original securely outside the public repository and clearly label the sanitised submission copy. Record timestamps, test version, input dataset version and any deviations. Distinguish observed evidence, human interpretation and hypotheses.

### Safety and privacy
Never commit `.venv/`, private key folders, passwords, access tokens, unredacted system identifiers or secrets. Test only authorised systems in the fictional training environment. Do not upload real credentials or data belonging to third parties.

### Status

Design By: Matthew Damola Ojelere
This repository is a submission scaffold. Replace the clearly marked templates with genuine experiment outputs; do not present sample or placeholder data as test results.
