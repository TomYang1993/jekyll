# Jekyll fork: clarify its purpose and retain the local documentation context

Review date: 2026-12-10 (UTC)

<!-- factory-inactive-repo-design:v1 -->

## What the repository does

Jekyll generates static sites from content, Markdown, Liquid templates, and configuration. This is an owned fork of the mature [jekyll/jekyll](https://github.com/jekyll/jekyll) project, not a standalone application. The fork contains the generator, templates, feature tests, unit tests, and upstream documentation; see the [README](https://github.com/TomYang1993/jekyll/blob/4b5126dda7f1e00d2701404b4f1ec2d155f40857/README.markdown).

## Current state and inactivity

- Latest default-branch commit: [4b5126d, “Update history to reflect merge of #5067 [ci skip]”](https://github.com/TomYang1993/jekyll/commit/4b5126dda7f1e00d2701404b4f1ec2d155f40857), 2016-07-11 18:20:23 UTC. The diff adds an ExcerptDrop item to the changelog.
- Newest development commit across all 28 branch tips: [5892dc2, “Update templates.md”](https://github.com/TomYang1993/jekyll/commit/5892dc2f95488778b7b69fd41220dc4812cd7cb2), on `patch-1`, 2016-07-12 17:51:42 UTC. It changes a syntax-highlighting language-count statement from 60 to 90 in `site/_docs/templates.md`.
- Inactivity: **3,803 full days** from the newer branch commit, not the older default-branch date. No branch tip indicates work within 30 days. Non-workflow documentation commits count; no generated workflow designs were found to exclude.
- The [default-branch comparison](https://github.com/TomYang1993/jekyll/compare/jekyll:master...TomYang1993:master) reports 0 ahead and 4,310 behind upstream at review time. This comparison does not erase or assess the separate `patch-1` change, nor imply upstream is inactive.
- A historical contribution/reference fork is a plausible interpretation. The local documentation branch supports that hypothesis, but current consumers and the owner's motivation are unknown.

## Outstanding work, CI, and dependency signals

- Open issues: 0 visible; the fork's issues are disabled. Open PRs: 0. No published GitHub releases were returned for the fork. There is no unresolved local issue or PR to rank. The old `patch-1` branch is an owner decision, not evidence of an open upstream PR or current blocker.
- Default-branch Actions runs: 0; head check runs: 0; commit statuses: 0. The inherited [Travis configuration](https://github.com/TomYang1993/jekyll/blob/4b5126dda7f1e00d2701404b4f1ec2d155f40857/.travis.yml) lists Ruby 2.1/2.2/2.3 and JRuby targets. External Travis results were not checked. README badges point to upstream and do not establish fork CI health.
- The [version file](https://github.com/TomYang1993/jekyll/blob/4b5126dda7f1e00d2701404b4f1ec2d155f40857/lib/jekyll/version.rb) says `3.2.0.pre.beta1`. The [gemspec](https://github.com/TomYang1993/jekyll/blob/4b5126dda7f1e00d2701404b4f1ec2d155f40857/jekyll.gemspec) constrains Liquid `~> 3.0`, Kramdown `~> 1.3`, and Rouge `~> 1.7`; the [Gemfile](https://github.com/TomYang1993/jekyll/blob/4b5126dda7f1e00d2701404b4f1ec2d155f40857/Gemfile) includes local fixture and optional dependency groups. No tracked lockfile or Dependabot/Renovate configuration was found.
- Actual resolved dependencies, current support, and advisory applicability are **unverified**. No dependency installation, scripts, builds, feature tests, or upstream automation ran. This is not a security audit.
- [History.markdown](https://github.com/TomYang1993/jekyll/blob/4b5126dda7f1e00d2701404b4f1ec2d155f40857/History.markdown) and inherited [contribution guidance](https://github.com/TomYang1993/jekyll/blob/4b5126dda7f1e00d2701404b4f1ec2d155f40857/.github/CONTRIBUTING.markdown) describe upstream history and process, not a fork-specific maintenance commitment. No separate fork roadmap was found.

## Recommended direction

Prefer **documentation work and maintain-as-is as a historical fork**, pending an owner decision. Clarify that current upstream documentation and release guidance do not describe the exact historical fork revision. Preserve the local documentation branch until its purpose is understood.

Alternative: revive only for a concrete fork-specific requirement or contribution. Being 4,310 commits behind does not justify a bulk sync, dependency churn, or automatic archive.

## Proposed next steps and design

### Now: establish the fork boundary (1–2 hours)

1. Owner identifies whether this is a contribution snapshot, dependency for a site, or historical reference.
2. Record the pinned fork revision, current upstream relationship, and the `patch-1` documentation edit without asserting that the old 90-language statement is still accurate.
3. Decide whether the local edit is already represented upstream, intentionally historical, or worth re-evaluating. Do not delete the branch or submit upstream changes in this review.

Acceptance: a reader can tell upstream project maturity from fork maintenance and can locate the only newest branch edit. Existing source, history, and branches remain untouched.

### Next: only if continued development is approved (1–2 days for investigation and design; migration separate)

1. Inventory actual downstream usage and any intentional fork-specific behavior across branches.
2. Compare retaining the snapshot, creating a fresh contribution branch from current upstream, and maintaining a long-lived fork. Choose based on that inventory rather than commit-count distance.
3. For a real site consumer, design a fixture-based compatibility check for Markdown/Liquid rendering, plugins, URLs, and generated output before proposing a migration. Verify authoritative dependency/support evidence at that point.

Acceptance: a separate proposal names the consumer, preserves required behavior, estimates migration scope, and defines validation without claiming inherited badges prove success. Risks include losing historical context, hidden downstream coupling, plugin incompatibility, and unintended upstream writes.

### Optional

Add a concise fork-status note or a pointer to current upstream guidance after deciding the purpose. Archive only if the owner explicitly chooses it and confirms no continuing consumers. No upstream publication, settings change, or merge is included here.

## Owner decisions and evidence

- Does any current site depend on this exact fork revision?
- What should happen to the historical `patch-1` documentation edit?
- Is there any requirement that actually needs a maintained fork instead of upstream Jekyll?

Evidence: [default source tree](https://github.com/TomYang1993/jekyll/tree/4b5126dda7f1e00d2701404b4f1ec2d155f40857), [local branch source](https://github.com/TomYang1993/jekyll/blob/5892dc2f95488778b7b69fd41220dc4812cd7cb2/site/_docs/templates.md), [branches](https://github.com/TomYang1993/jekyll/branches), [PR feed](https://github.com/TomYang1993/jekyll/pulls), [Actions](https://github.com/TomYang1993/jekyll/actions), and the pinned files above. Feed counts and comparisons are review-time snapshots.

This proposal is design/documentation only with no implementation changes. Validation is source/diff inspection only; no build/test result is claimed.
