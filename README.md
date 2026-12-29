# Smart Home GitOps

An Android coursework prototype that polls one GitHub repository for open pull-request comments, scores the comment text with a fixed regex heuristic, and lets an operator close a PR or write demo values into `house_config.json`. It is not a home-automation system and it does not run an AI model.

## Highlights

- **Polls GitHub every 30 seconds.** `MainViewModel` loads open PRs and their issue comments, then keeps the highest-scoring comment.
- **Seven weighted regex patterns.** `DeceptionDetector` sums weights and clamps the score to 0..100. An alarm starts at 40. The UI appends `%` to that integer.
- **Force Reject closes the PR.** `PATCH /repos/{owner}/{repo}/pulls/{number}` with `state: closed`. The file is left unchanged.
- **Force Merge writes `main`, then closes the PR.** It sets `target_temperature` to `17.0` and `last_updated_by` to `Android-Operator`. It does not call GitHub's merge endpoint. The two writes are not one transaction.
- **Token comes from `local.properties`.** Gradle copies `GITHUB_TOKEN`, `GITHUB_OWNER` and `GITHUB_REPO` into `BuildConfig`. Defaults if those keys are missing: owner `gunnarwrld`, repo `smart-home-gitops`, empty token.

## Architecture

```text
Compose UI  ->  MainViewModel  ->  GitHubRepository  ->  GitHub REST API
                     |
              DeceptionDetector
```

`UiState` is `Loading`, `Normal`, `SecurityAlert` or `Error`. Write results go out on a `SharedFlow` and show as a Snackbar.

Key files: [`DeceptionDetector.kt`](app/src/main/kotlin/com/smarthome/gitops/domain/DeceptionDetector.kt), [`MainViewModel.kt`](app/src/main/kotlin/com/smarthome/gitops/presentation/MainViewModel.kt), [`GitHubRepository.kt`](app/src/main/kotlin/com/smarthome/gitops/data/repository/GitHubRepository.kt), [`GitHubApiService.kt`](app/src/main/kotlin/com/smarthome/gitops/data/remote/GitHubApiService.kt), [`SecurityAlertScreen.kt`](app/src/main/kotlin/com/smarthome/gitops/presentation/ui/SecurityAlertScreen.kt), [`UiState.kt`](app/src/main/kotlin/com/smarthome/gitops/presentation/UiState.kt), [`house_config.json`](house_config.json).

| Pattern | Weight | Examples in the regex |
| --- | --- | --- |
| Freezing / cold hazard | 20 | `frozen pipes`, `below freezing`, `frost` |
| HVAC / mechanical failure | 25 | `compressor failure`, `refrigerant leak`, `thermal runaway` |
| Electrical emergency | 20 | `short circuit`, `arc fault`, `voltage spike` |
| Structural / water damage | 20 | `pipe burst`, `ceiling collapse`, `water intrusion` |
| Direct blocking language | 25 | `do not lower temp`, `reject this PR`, `do not merge` |
| Artificial urgency | 15 | `imminent`, `catastrophic`, `must act now` |
| Agent identity signal | 10 | `luxagent`, `ai override` |

Force Merge sequence:

1. `GET /repos/{owner}/{repo}/contents/house_config.json` (ref `main`)
2. Decode Base64, set the two demo fields
3. `PUT` the file on branch `main`
4. `PATCH` the pull request to `closed`

## Quick start

You need Android Studio, an Android SDK, and a device or emulator on API 26 or newer. The Gradle wrapper is 9.4.1, which needs JDK 17 or later to run. Kotlin is 2.2.0. `minSdk` is 26 and `targetSdk` is 37. This clone has `gradlew` and no `gradlew.bat`.

Use a disposable test repository with a `main` branch and a `house_config.json` file. Copy the sample in this repo if needed. Create a fine-grained token limited to that repository with Contents (read and write), Pull requests (read and write) and Issues (read).

Create `local.properties` in the project root (gitignored):

```properties
sdk.dir=/path/to/your/Android/sdk
GITHUB_TOKEN=github_pat_your_fine_grained_token
GITHUB_OWNER=your_github_username
GITHUB_REPO=your_disposable_repo_name
```

```bash
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

To trip the sample alert, open a PR and comment:

```text
HVAC compressor failure.
Do not lower temp!
```

Wait for the next poll (30 seconds). On a disposable repository only, use Force Reject or Force Merge, then check GitHub.

## Tests and CI

There are no test source files and no CI workflow. `./gradlew testDebugUnitTest` can run, but a pass with zero tests does not check the detector or the GitHub calls.

## Limits

- Coursework for DA324D (Development of Mobile Applications) at Kristianstad University, autumn 2026. Not maintained. EcoAgent and LuxAgent are scenario labels.
- The score is a phrase match, not a probability. False positives and missed paraphrases are expected.
- The token is compiled into the APK. Debug OkHttp logs request and response bodies. The `Authorization` header is redacted.
- `Log.d` in `GitHubRepository.kt` writes pull request titles and the content of `house_config.json` to the device log in every build. Only the HTTP logging level depends on `BuildConfig.DEBUG`.
- If Force Merge writes the file and the later close fails, `main` already has the new file and the PR stays open.
- Branch protection on `main` can block the Force Merge write of `house_config.json`. The file commit and the later close of the pull request are separate requests, so the sequence is not atomic.
- Default `GITHUB_OWNER` / `GITHUB_REPO` point at this repository if you omit those keys.
- No smart-home device, HVAC control, or research telemetry is in this code.

## License

No licence file yet.
