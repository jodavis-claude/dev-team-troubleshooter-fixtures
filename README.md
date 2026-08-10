# dev-team-troubleshooter-fixtures

Disposable fixture repository used exclusively by the `dev-team` plugin's
`plugins/dev-team/fixtures/workflow-troubleshoot/` dry-run harness to exercise the
`workflow-troubleshoot` skill's GitHub issue search/dedup/logging and fix/draft-PR flow
against a real repo, without ever touching `jodavis/agent-plugins`.

Every branch and issue in this repo is throwaway scenario state created by
`build_fixture.py` and may be reset or deleted at any time.
