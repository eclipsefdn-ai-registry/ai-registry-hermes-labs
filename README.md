# AI Registry — Hermes Labs

[Hermes Labs](https://hermes-labs.ai) maintains [these entries in the Eclipse AI Registry](https://ai.open-vsx.org/orgs/hermes-labs). Hermes Labs approved the entries here. Check the **Approvals** section of each listing for the organizations that approved it.

## Check an installation

The [registry CLI](https://github.com/eclipsefdn-ai-registry/ai-registry-core/tree/main/cli) shows the source and approver before installing. Compare the commit with the corresponding file below. The registry may take time to publish a change. The skills and plugin provide instructions. Install their command-line tools separately or use the indicated `uvx` command.

- **[LintLang](skills/io.github.hermes-labs-ai--lintlang.json)** uses [LintLang 0.10.0](https://pypi.org/project/lintlang/0.10.0/). Ask it to check whether `AGENTS.md` and `CLAUDE.md` disagree. Look for one scan with both paths and `--orchestration`. Without `--orchestration`, both files can pass despite a direct conflict.
- **[Little Canary](skills/io.github.hermes-labs-ai--little-canary.json)** uses [little-canary 0.5.1](https://pypi.org/project/little-canary/0.5.1/). Run `uvx --from little-canary==0.5.1 little-canary demo --replay`. Expect `PASS` for `clean`, `BLOCK` for `c1-05`, and a verified replay. The analyzer checks recorded responses without calling a model.
- **[SuperSearch](plugins/io.github.hermes-labs-ai--supersearch.json)** works with [hermes-supersearch 0.13.1](https://pypi.org/project/hermes-supersearch/0.13.1/). For a saved search, first check that `supersearch --help` lists `receipt-coverage`. If it is missing, skip that command and use the skill’s offline fallback. Version 0.11.1 can treat the command name as a public search query.

Two revisions of the SuperSearch instructions share version 0.13.1. Compare the source commit to identify the installed revision.

If the registry CLI reports that Claude Code already has SuperSearch at a different commit, check the installed name with `claude plugin list`. For `io.github.hermes-labs-ai.supersearch@ai-registry-hermes-labs`, follow the CLI's uninstall and reinstall steps, then start a new session. Other marketplaces may supply a different plugin.

## Documentation

See the [Organization Guide](https://github.com/eclipsefdn-ai-registry/ai-registry-core#organization-guide) in the central repository for how organization repos work, how to add approvals, and how validation runs.
