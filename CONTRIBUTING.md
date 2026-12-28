# Contributing

Issues are welcome. Use one of the two issue forms: [Bug report](https://github.com/georgeracu/sdd-skills/issues/new?template=bug-report.yml) for a broken install route, site page or scaffold file, and [Skill behaved unexpectedly](https://github.com/georgeracu/sdd-skills/issues/new?template=skill-behaviour.yml) for a skill that wrote the wrong artefact, skipped a step or passed a gate it should have blocked. A good issue shows one observed problem: the skill, the input, what the agent did and what the skill text says it should have done. Paste the relevant part of the artefact the skill wrote.

## Changing a skill

`plugins/sdd/skills/<name>/SKILL.md` is the single source of truth for what a skill does. The documentation site generates its skill pages from these files, so do not edit `site/src/content/docs/skills/`.

A behaviour change needs evidence from the skill's eval pack in `evals/<name>/`: a run before the change and a run after it, with the results committed. [AGENTS.md](AGENTS.md) describes the repository layout, how to run the evals and what to report before a paid run, and how to release. Open an issue before a large change, so that the approach can be agreed first.

## Checks before a pull request

1. Run `npm ci` and `npm run build` in `site/`. The build fails on a broken link, and on a skill folder with no entry in `site/skills.yaml`.
2. Run `npm run check` in `site/` if you want the skill structure result before you push. The `Skill structure` workflow runs it on every pull request, together with `claude plugin validate . --strict` and `claude plugin validate plugins/sdd --strict`.
3. Add a line to the `Unreleased` section of `CHANGELOG.md`.

## Writing style

British English, direct prose, and no em-dashes.

## Adding a skill

Add the folder under `plugins/sdd/skills/`, an entry in `site/skills.yaml`, and symlinks in `.claude/skills/sdd/` and `.agents/skills/sdd/` so this repository can use the skill on itself.

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

