# instructor-provision.sh keeps a stale session token

Source: PR 3 review, finding F2. needs-triage.

`instructor-provision.sh` overrides `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` from `INST_*` variables but does not unset `AWS_SESSION_TOKEN`. If the `INST_*` variables are unset, both keys are exported empty. The script also runs the provision and validate steps twice.

Owed check: run the script from a shell that holds leftover temporary credentials and confirm `aws sts get-caller-identity` returns the instructor user.
