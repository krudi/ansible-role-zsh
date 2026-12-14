# Agent instructions

`ansible-role-zsh` is an Ansible role, published to Ansible Galaxy as `krudi.zsh`, that installs zsh and Oh My Zsh
and writes the user's `~/.zshrc` from `templates/zshrc.j2`.

## Where knowledge lives

| Question                                         | Source                                                 |
| ------------------------------------------------ | ------------------------------------------------------ |
| What the role does, how to use it, its variables | `README.md`                                            |
| Variable defaults and their types                | `defaults/main.yml`, `meta/argument_specs.yml`         |
| Supported platforms and role dependencies        | `meta/main.yml`                                        |
| Test scenario (platforms, sequence, assertions)  | `molecule/default/`                                    |
| CI lint, test matrix and Galaxy release          | `.github/workflows/`                                   |
| Branch and commit message conventions            | `.github/CONTRIBUTING.md`                              |
| Repeatable workflows (commit, PR)                | `.ai/skills/<name>/SKILL.md` — pick by its description |
| Third-party skills                               | `skills-lock.json` (`npx skills`)                      |

This file owns the agent conventions.

## Non-negotiables

- The role is idempotent: a second run reports no changes. Molecule's `idempotence` step enforces it.
- Only Ubuntu jammy/noble and Debian bookworm/trixie are supported; every include in `tasks/main.yml` is guarded by
  `ansible_os_family == "Debian"`.
- The role has no role dependencies: `dependencies` in `meta/main.yml`, `requirements.yml` and
  `molecule/default/requirements.yml` stay empty unless one is added to all three.
- Oh My Zsh and `~/.zshrc` belong to `omz.user` (default `bob`, created by `molecule/default/prepare.yml`); the tasks
  reach that user with `become_user: "{{ omz.user }}"`. Plugins come only from `omz.plugins`; never hardcode them.

## Conventions

- `tasks/main.yml` only includes the `setup-*.yml` task files.
- Task names are descriptive sentence case; handler names describe the action.
- Variables are `snake_case`. Public variables live in a dict named after the tool (`zsh.write_file`, `omz.user`);
  internal variables in `vars/` are prefixed (`omz_dependencies`).
- Every public variable has a default in `defaults/main.yml`, an entry in `meta/argument_specs.yml` and a row in the
  `README.md` variables table; change all three together.
- Set `become: true` on the tasks that need it, never at play level.
- Adding a platform means updating `meta/main.yml`, the platforms in `molecule/default/molecule.yml`, the matrix in
  `.github/workflows/ci.yaml` and `README.md` together.

## Working rules

- `uvx lefthook install` enables the `lefthook.yml` pre-commit hook.
- Molecule creates and destroys its own `instance-*` Docker containers. Never start, stop or remove any other container
  on the host; after an interrupted run, clean up only with `molecule destroy`.
- If Docker is unavailable for Molecule, give the owner the `molecule test` command.

## Verification

`molecule test` provisions real containers, so run it deliberately rather than as a routine check. Both tools run at
the CI-pinned versions without a global install: `ansible-lint` is
`uvx --with-requirements requirements-ci.txt ansible-lint`, and `molecule <command>` is
`uvx --with-requirements requirements-ci.txt --from molecule molecule <command>`.

| Changed area                                                       | While iterating                                        | Before completion, when applicable                                      |
| ------------------------------------------------------------------ | ------------------------------------------------------ | ----------------------------------------------------------------------- |
| `tasks/`, `handlers/`, `templates/`, `defaults/`, `vars/`, `meta/` | `ansible-lint`                                         | `molecule test`                                                         |
| `molecule/`                                                        | `ansible-lint`; `molecule converge && molecule verify` | `molecule test`                                                         |
| `.github/workflows/`                                               | —                                                      | The `CI` workflow (`ci` check) on the PR                                |
| `README.md`, `AGENTS.md`, `.ai/`                                   | —                                                      | Variable tables match `defaults/main.yml` and `meta/argument_specs.yml` |

`molecule test` runs the `test_sequence` in `molecule/default/molecule.yml` on every platform;
`--platform-name instance-<distro>` limits it to one, as each CI matrix job does.
