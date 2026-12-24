# Sandbox for /integrate authorization

The live pipeline requires an authorized command, sandbox-only OCA label, real current-head approval and a synthetic candidate check. Publication uses a federated GitHub App. Only trunk is a live target. Sandbox labels do not certify any contributor agreement.

The simulation workflow runs the authorization suite against disposable Git repositories with simulated reviews. It has no publication token. The control workflow is the original PR #1 negative authentication test.
