# Release checklist

What to run before each release, on the release commit. Add a row to [Results](#results) for each release.

## Before the tag

- **GameTests with each supported ZAS³.** The [Adapter tests](https://github.com/west3436/expedition/actions/workflows/compat-adapters.yml) workflow runs them with the oldest ZAS³ Expedition supports (`zas_floor_version`), the newest (`zas_version`), and the newest with ZAS³'s content switched off. Its "older than supported" row runs with a ZAS³ older than the floor and passes only if the game refuses to load Expedition. Locally:

  ```
  ./gradlew :expedition:runGameTestServer
  ./gradlew :expedition:runGameTestServer -Pzas.version=floor
  ./gradlew :expedition:runGameTestServer -Pcontent=off
  ```

  Check the log for `All N required tests passed`: the exit code alone doesn't prove the server started.
- **One SS13 Framework.** In the newest run's log, the Mod List names `ss13_framework` once, and `FrameworkTests` passed. ZAS³ from 1.3.0 nests the framework too.
- **Compatibility matrix and integrity fuzz.** The nightly [Compatibility matrix](https://github.com/west3436/expedition/actions/workflows/compat-matrix.yml) and [Integrity fuzz](https://github.com/west3436/expedition/actions/workflows/integrity-fuzz.yml) runs on `main` are green, or run them from the Actions tab.
- **The release workflow.** A PR that changes `.github/workflows/release.yml` runs its build job, which collects the jars and writes the notes without releasing anything.
- **In game.** A person flies a shuttle to the Moon and back in survival, with the release's jars in a NeoForge instance's `mods` folder.

## The release

1. Tag the release commit on `main` `v<mod_version>`, such as `v0.1.0`. The [Release](https://github.com/west3436/expedition/actions/workflows/release.yml) workflow drafts a GitHub release with the jars and `SHA256SUMS.txt`, a pre-release while the version is 0.x. Read it, then publish it.
2. From the Actions tab, run [Publish API to Maven Central](https://github.com/west3436/expedition/actions/workflows/publish-api.yml) with the tag. It refuses a tag that isn't `v<mod_version>` or isn't on `main`, and needs the `CENTRAL_*` and `SIGNING_*` secrets.
3. Add the version's section to the [Changelog](Changelog).

## After the release

If the release has a new API version, set three lines in `gradle.properties`, so that builds check the API against what was just released:

| Line | Set it to |
|---|---|
| `api_baseline_version` | The API version released, such as `0.1.0` |
| `api_baseline_tag` | The tag of the release that has that jar, such as `v0.1.0` |
| `api_baseline_sha256` | The line for `expedition-api-<version>.jar` in the release's `SHA256SUMS.txt` |

`./gradlew :expedition-api:apiCompat` then downloads that jar from the release and compares.

## Results

| Date | Commit | Run by | GameTests | One framework | Nightlies | In game | Notes |
|---|---|---|---|---|---|---|---|
| 2026-11-24 | `6853366` (0.1.0) | Claude | All 135 passed with ZAS³ 1.3.0, the newest and the floor, on this machine. With ZAS³ 1.2.0 the game refused to load Expedition (`requires zas 1.3.0 or above`) | Yes: ZAS³ 1.3.0 and Expedition nest byte-identical `ss13-framework` and `ss13-framework-api` 0.3.0, and the run loaded one | Compatibility matrix green on 2026-11-24. Integrity fuzz failed on 2026-11-24 in 2 of 4 parts, both on `PlanetMobTests.keplers_new_chunks_spawn_its_creatures` ("the chunk isn't loaded yet"), not the fuzz: [#123](https://github.com/west3436/expedition/issues/123) | Pending: needs a person | Run on `81b105e`, the head of [#122](https://github.com/west3436/expedition/pull/122), whose tree is the release commit's |
