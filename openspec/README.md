# OpenSpec workflow

A three-step planning and delivery sequence: propose the change, apply the
approved tasks, then archive the completed change with its specs synced.

The steps are prompts for a spinloop factory work item. Each step runs as a
separate agent invocation, with workspace files passed between steps. Steps
use `prompt`; a workflow may use multiline `run` for a POSIX shell step with
only non-secret `SPINLOOP_*` metadata.
