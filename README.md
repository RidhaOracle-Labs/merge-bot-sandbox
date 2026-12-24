# Sandbox for /integrate authorization

The live pipeline requires an authorized command, sandbox-only OCA label, real current-head approval and a synthetic candidate check. Publication uses a federated GitHub App. Targets follow 8.0 → 8.4 → 9.7 → trunk. Each candidate must preserve its own version.txt marker and introduce only the expected forward-test.txt change. Sandbox labels do not certify any contributor agreement.

The simulation workflow runs the authorization suite against disposable Git repositories with simulated reviews. It has no publication token. The control workflow is the original PR #1 negative authentication test.
