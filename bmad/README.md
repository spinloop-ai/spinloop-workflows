# BMAD-style workflow

A BMAD-inspired delivery sequence: analyse the problem, plan the phases,
implement them with tests, and review the result. It is a workflow prompt set,
not a dependency on a separate BMAD installation. Steps use `prompt` for agent
work; a workflow may instead use a multiline `run` for a POSIX shell step with
only non-secret `SPINLOOP_*` metadata.
