# Bare workflow

A focused-task workflow. It inspects the workspace, makes the requested
change, runs relevant tests, and reports the result without adding a design or
review phase. Its `prepare` step uses a multiline `run` command; its `run` step
uses `prompt`. Shell steps receive only non-secret `SPINLOOP_*` workflow
metadata.
