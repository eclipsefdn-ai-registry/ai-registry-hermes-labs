# AI Registry — Hermes Labs

[Hermes Labs](https://hermes-labs.ai) maintains [these entries in the Eclipse AI Registry](https://ai.open-vsx.org/orgs/hermes-labs). Hermes Labs approved the entries here. Check the **Approvals** section of each listing for the organizations that approved it.

## Install skills in a Theia workspace

Theia AI [scans the workspace’s `.agents/skills` directory](https://github.com/eclipse-theia/theia/blob/2e160c34663150befcf12272a9504583402c691d/packages/ai-core/src/browser/skill-service.ts#L293-L298). The stock Theia IDE feeds did not list these skills on December 14, 2026. Workspace discovery works independently of that listing.

Review the source pin for [LintLang](skills/io.github.hermes-labs-ai--lintlang.json), [Little Canary](skills/io.github.hermes-labs-ai--little-canary.json), [Eval Coverage Check](skills/io.github.hermes-labs-ai--eval-coverage-check.json) or [Hermes Rubric](skills/io.github.hermes-labs-ai--hermes-rubric.json) first. From the workspace root, run the command for the skill you want with Node.js 22.20 or later:

```sh
npx @eclipsefdn/ai-registry@0.1.0 install skill io.github.hermes-labs-ai/lintlang --agent universal --require-approval-from hermes-labs
npx @eclipsefdn/ai-registry@0.1.0 install skill io.github.hermes-labs-ai/little-canary --agent universal --require-approval-from hermes-labs
npx @eclipsefdn/ai-registry@0.1.0 install skill io.github.hermes-labs-ai/eval-coverage-check --agent universal --require-approval-from hermes-labs
npx @eclipsefdn/ai-registry@0.1.0 install skill io.github.hermes-labs-ai/hermes-rubric --agent universal --require-approval-from hermes-labs
```

The approval flag checks for Hermes Labs’ own approval. Confirm the source and commit in the prompt, then choose **Project**. You can decline the optional find-skills install. Check `.agents/skills/<name>/SKILL.md` before using it. Other agents that read this directory can also load the skill. In a headless test with a clean workspace, Theia AI 1.78.0’s skill service found both `lintlang` and `little-canary`.

## Install SuperSearch in Claude Code

The registry generates a [Claude Code marketplace](https://ai.open-vsx.org/api/v1/orgs/hermes-labs/marketplace.json) from this organization’s plugin approvals. Check `claude plugin list` first to avoid installing a second copy.

```sh
claude plugin marketplace add https://ai.open-vsx.org/api/v1/orgs/hermes-labs/marketplace.json
claude plugin install io.github.hermes-labs-ai.supersearch@ai-registry-hermes-labs
claude plugin list
```

Look for the full plugin ID above and an enabled status. In a fresh profile, Claude Code 2.1.346 installed version 0.13.1. The installed `skills/supersearch/SKILL.md` matched the [approved revision](https://github.com/hermes-labs-ai/supersearch/blob/e7ce51227503e1f0e3043476123aa20443803313/skills/supersearch/SKILL.md) byte for byte (SHA-256 `c3698376bafa176db47703981cf9bb331342020d5817f8611ab942cb553eaf22`).

## Check an installation

The [registry CLI](https://github.com/eclipsefdn-ai-registry/ai-registry-core/tree/main/cli) shows the source and approver before installing. Compare the commit with the corresponding file below. The registry may take time to publish a change. The skills and plugin provide instructions. Install their command-line tools separately or use the indicated `uvx` command.

- **[LintLang](skills/io.github.hermes-labs-ai--lintlang.json)** uses [LintLang 0.10.0](https://pypi.org/project/lintlang/0.10.0/). Ask it to check whether `AGENTS.md` and `CLAUDE.md` disagree. Look for one scan with both paths and `--orchestration`. Without `--orchestration`, both files can pass despite a direct conflict. Ask for a shareable review to draft verdict totals, finding counts and coverage gaps locally.
- **[Little Canary](skills/io.github.hermes-labs-ai--little-canary.json)** uses [little-canary 0.5.1](https://pypi.org/project/little-canary/0.5.1/). Run `uvx --from little-canary==0.5.1 little-canary demo --replay`. Expect `PASS` for `clean`, `BLOCK` for `c1-05`, and a verified replay. The analyzer checks recorded responses without calling a model.
- **[Eval Coverage Check](skills/io.github.hermes-labs-ai--eval-coverage-check.json)** helps reviewers interpret [Eval Coverage Check 0.4.2](https://pypi.org/project/eval-coverage-check/0.4.2/) receipts. If the checker rejects an ambiguous scorer after an Inspect rescore, keep the original log and use distinct scorer names before comparing runs. Try the [two synthetic comparisons](https://github.com/hermes-labs-ai/eval-coverage-check/blob/8996c57a6b8b2472dcbc52d5cd2ba0121ff2d5a3/README.md#can-the-same-reported-gain-hide-opposite-changes). Both reported pass rates rise from 25% to 50%. Ask which cases were scored both times and which changed. Only A and B have both scores. A regresses in one comparison and improves in the other. For your own runs, share only aggregate counts and keep raw logs private.
- **[Hermes Rubric](skills/io.github.hermes-labs-ai--hermes-rubric.json)** helps reviewers check the citations and coverage behind an assessment. Open the [synthetic report](https://github.com/hermes-labs-ai/hermes-rubric/blob/eefee5413d2c6749763c5f70ba7848e5ee30db70/examples/junit/examples/partial.md) and ask why the example policy holds a score of 9 out of 10. The assessment inspected only 29 of 77 bytes, and the example policy requires complete coverage. You can inspect this report without an assessment backend. Running a new assessment requires the separate Python package and a backend appropriate for the data.
- **[SuperSearch](plugins/io.github.hermes-labs-ai--supersearch.json)** works with [hermes-supersearch 0.13.1](https://pypi.org/project/hermes-supersearch/0.13.1/). For a saved search, first check that `supersearch --help` lists `receipt-coverage`. If it is missing, skip that command and use the skill’s offline fallback. Version 0.11.1 can treat the command name as a public search query.

Two revisions of the SuperSearch instructions share version 0.13.1. Compare the source commit to identify the installed revision.

If the registry CLI reports that Claude Code already has SuperSearch at a different commit, check the installed name with `claude plugin list`. For `io.github.hermes-labs-ai.supersearch@ai-registry-hermes-labs`, follow the CLI's uninstall and reinstall steps, then start a new session. Other marketplaces may supply a different plugin.

## Documentation

See the [Organization Guide](https://github.com/eclipsefdn-ai-registry/ai-registry-core#organization-guide) in the central repository for how organization repos work, how to add approvals, and how validation runs.
