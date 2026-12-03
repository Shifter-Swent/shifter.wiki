# Play Console

How Shifter is built for the Play Store and who holds what (#687). The Play Console itself waits for the developer account (#777).

## Data safety

The **account deletion URL** the Data safety form asks for is https://shifter-swent.github.io/shifter/delete-account.html. The requests it leads to are handled as [[Account deletion requests]] says.

## Release a new version

The [Build release bundle](https://github.com/Shifter-Swent/shifter/actions/workflows/release.yml) workflow (`release.yml`) builds the app bundle (AAB), signed with our **upload key**.

1. Go to **Actions → Build release bundle**, then click **Run workflow**.
2. Keep **Branch: `main`**: the `release` environment refuses any other branch.
3. Type the **versionCode**, the next one in the table below, then click **Run workflow**.
4. Open the run. It waits on **"Waiting for review"** until the reviewer of the `release` environment, Yuael ([@yuaelTek](https://github.com/yuaelTek)), approves it: **Review deployments → `release` → Approve and deploy**.
5. About 10 minutes later, the run is green and its **Artifacts** hold `shifter-release-<versionCode>`. It contains:
   - `app-release.aab`, to upload to the Play Console;
   - `mapping.txt`, to upload with it, so Play turns the crash traces of this bundle back into readable code.

GitHub keeps the artifact for **90 days**: download it before then if Play still needs it.

### Version codes

Play refuses a bundle whose versionCode is not **higher than every bundle uploaded before**, even a deleted one. The `versionName` stays the one in `app/build.gradle.kts`.

| versionCode | Date | Run | Uploaded to Play |
|---|---|---|---|
| 1 | 3 Dec 2026 | [47155267684](https://github.com/Shifter-Swent/shifter/actions/runs/47155267684) | Not yet (#777) |

**Next: 2.** Add a row here after each run.

## What the workflow checks

- **Check the secrets**: every secret below is set, or the run stops and names the one missing.
- **Build the bundle**: `./gradlew bundleRelease -Pshifter.release=true -Pshifter.versionCode=N`. With `shifter.release`, Gradle fails on any missing value instead of building an unsigned bundle. The passwords only go through environment variables.
- **Check the signature**: the bundle is signed, and its certificate's SHA-256 is the upload key's (`UPLOAD_CERT_SHA256`), not another key's.
- **Remove the keystore**: the keystore and `local.properties` are deleted from the runner, even after a failure.

## Secrets

In **Settings → Environments → `release`**, which only accepts `main` and needs the approval of Yuael ([@yuaelTek](https://github.com/yuaelTek)):

| Name | Kind | What it holds |
|---|---|---|
| `UPLOAD_KEYSTORE_BASE64` | Secret | The upload keystore (PKCS12), in base64 |
| `UPLOAD_KEYSTORE_PASSWORD` | Secret | Its password, also the key's |
| `UPLOAD_KEY_ALIAS` | Secret | The key's alias: `upload` |
| `UPLOAD_CERT_SHA256` | Variable | The SHA-256 of the upload certificate (below) |

`LOCAL_PROPERTIES` (with `MAPS_API_KEY`) is a **repository** secret, shared with the CI.

## The upload key

- **Who holds it**: Yuael ([@yuaelTek](https://github.com/yuaelTek)). The keystore and its password are **never** in the repository, an issue, a PR or a chat.
- **Backup**: Luigi ([@luigiIeracitano](https://github.com/luigiIeracitano)) keeps a second copy, with the file and the password sent through **two different channels** (or a password manager).
- **Its certificate's SHA-256**:
  `96:CF:A0:42:36:FC:6C:48:4A:B9:C4:50:4B:CB:56:31:CE:15:66:22:BA:C5:1D:4E:59:AB:04:CC:D9:22:06:D0`
- **If it is lost or leaked**: with Play App Signing, Google keeps the real app signing key, so the upload key can be replaced (Play Console → **Setup → App signing → Request upload key reset**). Then generate a new key, and update the three secrets and `UPLOAD_CERT_SHA256`.

## When a run fails

| Message | Fix |
|---|---|
| `X is not set in the release environment` | Set `X` in the `release` environment (table above). |
| `No key with alias '***' found` (step Build the bundle) | `UPLOAD_KEY_ALIAS` is wrong: `gh secret set UPLOAD_KEY_ALIAS --env release --body upload`. |
| `Keystore was tampered with, or password was incorrect` | `UPLOAD_KEYSTORE_PASSWORD` is wrong: the key holder sets it again with `gh secret set UPLOAD_KEYSTORE_PASSWORD --env release`, typing it in their own terminal. |
| `The bundle is signed with …, not the upload key …` | `UPLOAD_KEYSTORE_BASE64` holds another key, or `UPLOAD_CERT_SHA256` is wrong. |
| A Kotlin compile error | `main` itself does not build, e.g. two PRs merged without a rebase (#906): fix `main` first. |

A failed run used no versionCode: run it again with the same number.

## Still to do (#777)

Once the developer account exists:

1. Create the app with the package `com.swent.shifter` and turn on **Play App Signing**, registering our upload key.
2. Upload `shifter-release-1` to **Internal testing** and add the team as testers.
3. Copy the **app signing key's SHA-256** from **Setup → App signing** for Play Integrity and App Check (#761).
