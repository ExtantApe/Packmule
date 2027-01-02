# Changelog

Notes for released versions are in `docs/releases/`.

## Unreleased

- Shorter player messages, both now fit on one chat line: the download-failed and pack-unavailable notes. A server that already has a `config.yml` keeps its saved wording until those two lines are removed or edited. Tested: unit tests (`./gradlew build`, 51) and the leak check. Not tested: the bot suite (its expected strings were updated but not run) and a real game client.
