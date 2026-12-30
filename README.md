# spinloop workflows

A public catalogue of reusable [spinloop](https://github.com/spinloop-ai/spinloop)
workflows. Each directory is one workflow bundle: `workflow.yaml` defines the
ordered steps, and the other files are retained alongside it in spinloop's
local cache.

## Use the catalogue

With the `spinloop workflow` commands available in your spinloop release:

```sh
# list available workflows and whether they are cached
spinloop workflow ls

# fetch one workflow and its associated files
spinloop workflow pull spinloop-ai/spinloop-workflows/design-build-review

# print its workflow.yaml
spinloop workflow show spinloop-ai/spinloop-workflows/design-build-review

# remove only its cached copy
spinloop workflow rm spinloop-ai/spinloop-workflows/design-build-review
```

The default repository is `github.com/spinloop-ai/spinloop-workflows`. Use
`--repo` on any subcommand to select another Git repository or a local Git
mirror:

```sh
spinloop workflow ls --repo another-org/some-workflows
spinloop workflow pull openspec --repo another-org/some-workflows
```

A path-only argument uses `--repo`, or the official default when the flag is
absent. A fully qualified ID identifies both the repository and path:

- `spinloop-ai/spinloop-workflows/some-workflow` — short GitHub form
- `git@github.com:another-org/some-workflows/some-workflow` — SSH form
- `https://github.com/another-org/some-workflows/some-workflow` — HTTPS form

## Use a workflow in a factory item

Set the item's `workflow` field to the qualified ID. The factory fetches a
missing workflow into its cache and runs the steps like a local workflow:

```yaml
- id: shared-design
  workflow: spinloop-ai/spinloop-workflows/design-build-review
  dir: ./shared
```

```yaml
- id: ssh-design
  workflow: git@github.com:another-org/some-workflows/some-workflow
  dir: ./ssh
```

Existing local names from `workflows.yaml` continue to work unchanged. See the
[spinloop workflow guide](https://docs.spinloop.ai/guides/workflows/) and
[command reference](https://docs.spinloop.ai/commands/workflow/) for details.

## Bundle format

Each workflow directory contains:

```yaml
name: example
steps:
  - name: prepare
    run: |
      printf 'workspace ready\n' > WORKSPACE.txt
  - name: second
    prompt: Do the next part, using the workspace files from the first.
```

Steps use the same `name`, `prompt` or multiline `run`, and optional `tags`
fields as local `workflows.yaml` definitions. A step declares exactly one of
`prompt` or `run`; shell commands use POSIX `/bin/sh -c`. Shell steps receive
only non-secret `SPINLOOP_*` workflow metadata, never credentials or the
factory environment. Associated files stay in the cached bundle; they are not
automatically copied into an item's workspace.

## Included workflows

| Workflow | Steps | Purpose |
| --- | --- | --- |
| `openspec` | propose, apply, archive | Plan, implement, and archive an OpenSpec change |
| `design-build-review` | design, implement, review | Design a change, build it with tests, and review it |
| `bare` | prepare, run | Prepare the workspace, then complete one focused task without extra phases |
| `bmad` | analyse, plan, implement, review | A BMAD-inspired discovery and delivery sequence |

Pulled workflows are stored beneath spinloop's resolved config directory under
`workflows/`. `SPINLOOP_CONFIG_DIR` overrides that location. Pulling does not
modify the current project.
