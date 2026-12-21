# Lab & Logic backend deployment runbook

![KARMA कर्म — Karma, lemma karman. Dictionary gloss: action, work, deed, function, duty, practice. A light Wiki and document header using the Karma role icon; project metaphor: ascending steps for approved implementation.](https://raw.githubusercontent.com/breierron/kriyastack/main/assets/headers/karma-wiki-light.svg)

Use this runbook to deploy the private, API-only `lab-and-logic` service in `lab-and-logic-dev` (`us-central1`) when the owner has authorized the deployment. It follows the [successful #45 deployment](https://github.com/breierron/kriyastack-trivia/issues/45#issuecomment-7900213703), not Cloud Run source deployment. It does not cover the hosted frontend.

> - **Role:** Karma — implementation
> - **Authenticated account:** `@breierron`
> - **Date:** 2026-12-21
> - **Contribution:** Documented the private backend build, deployment, and verification procedure.
> - **Public rationale:** [#43](https://github.com/breierron/kriyastack-trivia/issues/43) asks for one safe path a human can follow from the verified #45 deployment.
> - **Craft and learning note:** Separate permission checks from permission changes, and keep the staged source generation, image digest, and runtime bank generation distinct throughout.
> - **Sources:** [#45 deployment](https://github.com/breierron/kriyastack-trivia/issues/45#issuecomment-7900213703), [#23 operating checks](https://github.com/breierron/kriyastack-trivia/issues/23#issuecomment-7900419134), [owner confirmation](https://github.com/breierron/kriyastack-trivia/issues/23#issuecomment-7927873712), [#21 IAM history](https://github.com/breierron/kriyastack-trivia/issues/21#issuecomment-7850367347), and the Google documentation linked below.
> - **Status:** Text-only operating guidance.
> - **Uncertainty and limits:** The documentation walkthrough does not repeat the deployment. Live Storage read counts were unavailable in the original checks.
> - **Authority:** The owner retains approval authority and must authorize future deployments. The [revised #43 approval](https://github.com/breierron/kriyastack-trivia/issues/43#issuecomment-7929174287) covers the text-only documentation, not operational changes.

**2026-12-21 revision (text-only scope):** The walkthrough and permissions review clarified staging and build readback, private candidate testing, and named-revision rollback. The coordinator’s authenticated readback corroborated the completed #45 build structure; it did not inspect the original submitted request or establish the resolved digest behind the historical builder tag. The #45 deployment path and #23 operating evidence are unchanged.

## 1. Check access before staging

Get the reviewed commit, approved staging bucket, image repository, dedicated account names, and approved bank pin from the existing private handoff. Confirm the target project and region explicitly. If a service already exists, record its tested revision, digest, exact bank pairing, and traffic before touching it. Keep all private values and raw outputs in the approved private handoff only. The table describes effective permissions, not a request to add bindings.

**Before uploading or reusing any staged archive**, locate the owner-approved complete regional Cloud Build recipe and current vetted Google builder reference in the private handoff for this deployment. The recipe should identify the region, dedicated build identity, storage source fields (fill in the verified generation after upload), log mode, exact pack tool image and builder reference, all steps and arguments, and the intended image destination. If you cannot locate or verify the recipe and builder, privately ask the owner for **“Lab & Logic — approved regional Cloud Build recipe and current vetted builder reference”** (request label, not a claim that an entry with this name exists). Stop before staging until the owner provides or identifies the vetted recipe and builder. The completed #45 build is comparison evidence only; it is not the complete submitted recipe or approval to use the builder now.

| Who | Where | Permission and purpose | Existing evidence vs. preflight |
| --- | --- | --- | --- |
| Human deployer (the authorized owner in #45) | Build project; approved source staging bucket; the dedicated builder identity | `cloudbuild.builds.create` and `cloudbuild.builds.get` to submit and inspect the regional build; `cloudbuild.operations.get` if the operator polls the returned operation. `storage.objects.create` to upload under a new name (or use an already-staged approved generation), and `storage.objects.get` to inspect and download that exact generation; `iam.serviceAccounts.actAs` on the builder. An operator who reads build logs separately needs Cloud Logging read access, normally project **Logs Viewer** (`roles/logging.viewer`) for standard Cloud Logging logs. | The owner used the existing path; exact minimal human bindings were not inventoried. Check effective access; don't add roles just to match this table. Logs Viewer is not a build-status permission, and builder Logs Writer does not grant operator log read. |
| Human deployer | Cloud Run service (project for initial creation), runtime service account, image repository | Cloud Run Developer capabilities to deploy a revision (and create the service if absent), Service Account User (`actAs`) on the runtime identity, and Artifact Registry Reader capabilities on the repository. Read access to service, project/ancestor policy and applicable role definitions is needed to verify private invocation; metadata access to verify the bank pin must come from an already-authorized reader. | #45 used existing access. These capabilities don't authorize policy edits. Explicitly changing the Invoker IAM check requires additional permissions; don't toggle it as a troubleshooting shortcut. |
| Dedicated Cloud Build account | Build project; private source staging bucket; target image repository | **Logs Writer** (`roles/logging.logWriter`) at project scope for `CLOUD_LOGGING_ONLY`; **Storage Object Viewer** (`roles/storage.objectViewer`) on the staging bucket to read the submitted archive; **Artifact Registry Writer** (`roles/artifactregistry.writer`) on the repository to push the image | Already verified in [#21](https://github.com/breierron/kriyastack-trivia/issues/21#issuecomment-7850367347); the dedicated account built successfully in #45. No Editor, project-wide Artifact Registry Writer, project-wide Object Viewer, bank access, or legacy builder grant is needed for it. |
| Dedicated Cloud Run runtime reader | Private bank bucket | **Storage Object Viewer** (`roles/storage.objectViewer`) allows reading and listing objects in its scope; it is not restricted to one object generation. The application uses ADC and its loader, not the IAM role, selects only the configured generation with a match precondition. No writer role, key, credential-file override, or project-level Storage grant is needed. | Existing bucket grant and no project role recorded in [#23](https://github.com/breierron/kriyastack-trivia/issues/23#issuecomment-7900419134). |
| Authorized invoker (owner) | Target Cloud Run service | Effective `run.routes.invoke`. Cloud Run Invoker (`roles/run.invoker`) is the service-scoped role for separately approved access, not an instruction to grant it here. | Owner already had effective invocation in #45 without a service-level binding. No public or tester binding; the Google-managed Cloud Run service agent was also present in the project permission review and is not a human invoker or the app runtime identity. |

Use the [Cloud Build IAM reference](https://docs.cloud.google.com/build/docs/iam-roles-permissions), [user-managed builder and log requirements](https://docs.cloud.google.com/build/docs/securing-builds/configure-user-specified-service-accounts), [operator log-read requirements](https://docs.cloud.google.com/build/docs/securing-builds/store-manage-build-logs#view-gcp), [Cloud Run image deployment roles](https://docs.cloud.google.com/run/docs/deploying#required_roles), and [Invoker IAM check guidance](https://docs.cloud.google.com/run/docs/authenticating/public). Google’s Cloud Run service agent handles platform image pulls; do not grant the runtime bucket reader image-writer rights. A cross-project image repository has separate prerequisites and is not the #45 setup.

The Console steps below follow Google’s public instructions. The signed-in Console walkthrough and screenshots are tracked in [#47](https://github.com/breierron/kriyastack-trivia/issues/47); these directions are not a claim that the project’s signed-in panels were independently verified.

### Project IAM: Logs Writer

Open [IAM & Admin → IAM](https://console.cloud.google.com/iam-admin/iam) and select the target project. In **View by principals**, filter to the dedicated builder. Verify **Logs Writer** and whether the binding is directly on this project. The entry point for an independently approved new binding is **Grant access**; for an existing principal, use **Edit principal**. For this inspection, don't save or change anything.

### Cloud Storage: private staging bucket

Open [Cloud Storage → Buckets](https://console.cloud.google.com/storage/browser), select the approved **source staging** bucket (not the bank bucket), and open **Permissions**. The **Public access** card reports public-access posture; the **Permissions** list is where you verify the bucket-level **Storage Object Viewer** binding for the builder. **Grant access** is the bucket IAM entry point, not the public-access control. Don't open the bank’s object list or save a change.

Before any upload, positively confirm effective [Public Access Prevention (PAP)](https://docs.cloud.google.com/storage/docs/public-access-prevention), either enforced on this bucket or confirmed by effective inherited policy. `Inherited` by itself is not proof of enforcement. If PAP is not effective, verify applicable bucket and inherited IAM grants and, if [uniform bucket-level access](https://docs.cloud.google.com/storage/docs/uniform-bucket-level-access) is off, the relevant bucket, default object and existing object ACLs (as applicable) cannot expose the archive to `allUsers` or `allAuthenticatedUsers`. PAP only prevents public IAM/ACL grants; in either case verify access is limited to expected principals and do not issue or share signed URLs. Stop before staging if privacy or relevant access is unresolved.

### Artifact Registry: add principal at repository scope

Open [Artifact Registry → Repositories](https://console.cloud.google.com/artifacts). Select the approved regional Docker repository with the **checkbox in the repository list**, not by opening its name. If the panel is closed, use **Show Info Panel**. In the right-hand panel, select **Permissions** and locate **Add Principal**. Verify the dedicated builder has **Artifact Registry Writer** here, not at project scope. Do not enter a principal or save any change.

Console references: [project access](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access), [bucket access](https://docs.cloud.google.com/storage/docs/access-control/using-iam-permissions), and [repository-specific roles](https://docs.cloud.google.com/artifact-registry/docs/access-control#grant-repo). If the selected resource, effective permission, or source of a grant is unclear, stop and ask the owner rather than granting broader access.

## 2. Audit and stage the exact source archive

1. Use the approved Git commit, not a working-tree upload. The #45 evidence records commit `4d81bf9a39b6a1c04647e2c27a03a88e3f05618a` and seven regular API source files. For that source layout the API-only file set is shown below; use a separately reviewed allowlist if a future commit changes it.
2. Build the archive in private scratch. This example uses a POSIX-style shell, Git, and `tar`. Set `REVIEWED_COMMIT` to the approved full SHA and `ARCHIVE` to a new `.tar.gz` path outside the checkout.

   ```sh
   git -c core.autocrlf=false archive --format=tar.gz --output="$ARCHIVE" "$REVIEWED_COMMIT" -- \
     requirements.txt trivia/__init__.py trivia/cloud.py trivia/gcs_bank.py \
     trivia/question_bank.py trivia/round_api.py trivia/rounds.py
   tar -tvzf "$ARCHIVE"
   ```

3. Inspect the actual archive: seven allowlisted regular files (directory records are not files), no unexpected paths, links, GUI, data or bank files, credentials, caches, or unrelated files. Compare file contents to the reviewed Git blobs. The #45 comparison accounted for Windows line endings; `-c core.autocrlf=false` suppresses this checkout’s automatic CRLF conversion for this command only. If contents differ from the approved source, stop.
4. Only after both step 1 checks pass (owner-approved recipe and current vetted builder, and staging privacy), use a unique object name in the approved staging bucket. Set `STAGED_OBJECT_URI` to its `gs://` URI (without a generation), and `DOWNLOADED_ARCHIVE` to a new path in private scratch. Use the [create-only precondition](https://docs.cloud.google.com/storage/docs/request-preconditions#special-case) and [`gcloud storage cp` version-specific output](https://docs.cloud.google.com/sdk/gcloud/reference/storage/cp#--print-created-message):

   ```sh
   gcloud storage cp --if-generation-match=0 --print-created-message \
     "$ARCHIVE" "$STAGED_OBJECT_URI"
   ```

   If the upload fails or the resulting version cannot be attributed to this upload, stop. Record the version-specific URI from the successful upload privately as `STAGED_VERSION_URI` (the object URI followed by `#` and the decimal generation). Check it is the expected bucket and unique object. For an explicitly approved reuse, use the already approved version-specific URI rather than querying the latest version.

   ```sh
   gcloud storage cp --do-not-decompress "$STAGED_VERSION_URI" "$DOWNLOADED_ARCHIVE"
   cmp "$ARCHIVE" "$DOWNLOADED_ARCHIVE"
   ```

   Stop if the generation-qualified download fails or `cmp` reports any difference. SHA-256 equality between the two files is an alternative byte-integrity check. Use that decimal source generation in the Build request. Never overwrite or use a mutable reference, and never stage source in the bank bucket.

## 3. Submit the archive generation directly to regional Cloud Build

1. Use the approved direct Cloud Build request configuration. The [regional Create endpoint](https://docs.cloud.google.com/build/docs/api/reference/rest/v1/projects.locations.builds/create) is `POST /v1/projects/PROJECT/locations/REGION/builds` on `cloudbuild.googleapis.com`, with `REGION=us-central1`. Authenticate as the authorized deployer with an OAuth access token using the approved client; keep credentials out of request files, terminal transcripts, and shared output. Use [Google’s REST submission guide](https://docs.cloud.google.com/build/docs/running-builds/submit-build-via-cli-api#api) for the request mechanics.
2. Set `source.storageSource.bucket` and `.object` to the approved staging bucket and exact object name (no `gs://` scheme or generation suffix), and `.generation` to the recorded decimal generation **as a JSON string**. Set `serviceAccount` to `projects/PROJECT/serviceAccounts/BUILDER_EMAIL` and `options.logging` to `CLOUD_LOGGING_ONLY`. These are fields in the Build request body, not arguments to Cloud Run. See [StorageSource](https://docs.cloud.google.com/build/docs/api/reference/rest/v1/projects.builds#Build.StorageSource).
3. Use the reviewed buildpack steps and a unique target image tag under the approved Docker repository. Declare the target image under `images` so the result records the pushed digest. The following **JSON args fragment** shows only the entrypoint pair for the direct `pack` step, not a complete build request. Keep the entire `GOOGLE_ENTRYPOINT=…` value in **one** array element, adjacent to `--env`.

   ```json
   [
     "--env",
     "GOOGLE_ENTRYPOINT=exec uvicorn trivia.cloud:create_app --factory --host 0.0.0.0 --port \"$$PORT\" --workers 1 --no-access-log"
   ]
   ```

   Supply the request as a JSON file created with an editor or JSON serializer; don't interpolate the JSON into an unquoted shell heredoc or a double-quoted shell command. The submitted JSON has `$$PORT`; [Cloud Build escaping](https://docs.cloud.google.com/build/docs/configuring-builds/substitute-variable-values#using_user-defined_substitutions) reduces that to literal `$PORT` in the single argument passed to `pack` (`--port "$PORT"` inside the entrypoint value). Invoke `pack` directly, not through `sh -c`; the build-time processes must not expand the port. Cloud Run provides `PORT` at runtime.

   The coordinator’s 2026-12-21 authenticated readback of the [#45 regional build record](https://console.cloud.google.com/cloud-build/builds;region=us-central1/1ea550fc-aec0-43a7-9c53-cf4bde13793e?project=lab-and-logic-dev) confirmed `SUCCESS`, `CLOUD_LOGGING_ONLY`, and the presence of the dedicated build account and a source generation. In the first step, a digest-pinned tool image ran `pack` directly with `build`, a Google builder reference, `--network`, `--env` with the whole entrypoint in one argument, and `--publish`. The second step used the Cloud Build Docker tool to `pull` the image; the build results recorded a digest. The Build readback shows one literal `$` in `$PORT`, consistent with the submitted-template `$$PORT` example above. The raw pre-substitution request was not inspected.

   The recorded Google builder reference used `:latest`; that is historical evidence, not a reproducible pin or a recommendation to reuse the current tag. Before any future submission, compare the proposed request privately against the authorized #45 record and the current approval: exact builder identity, source bucket/object/generation, build tool image and Google builder reference, steps and argument boundaries, entrypoint, and declared output image. Confirm the approved builder for this deployment; if the full recipe, its inputs, or any differences cannot be verified and authorized, stop. Keep the actual source values, private references, and raw Build record out of public evidence.

4. Regional Create returns an operation. Read the build ID from `metadata.build.id` in the [Create response](https://docs.cloud.google.com/build/docs/running-builds/submit-build-via-cli-api#api), then use regional [`builds.get`](https://docs.cloud.google.com/build/docs/api/reference/rest/v1/projects.locations.builds/get) (`GET /v1/projects/PROJECT/locations/us-central1/builds/BUILD_ID`) or the equivalent `gcloud builds describe BUILD_ID --project=PROJECT --region=us-central1`. If you poll the operation itself, use its returned **name**, not the build ID, and the matching [`locations.operations.get`](https://docs.cloud.google.com/build/docs/api/reference/rest/v1/projects.locations.operations/get) or [`operations.get`](https://docs.cloud.google.com/build/docs/api/reference/rest/v1/operations/get) route. A completed operation is not enough: confirm build status `SUCCESS`, the dedicated builder, and that `sourceProvenance.resolvedStorageSource` matches the bucket/object/generation you audited. Verify the matching `results.images[]` digest in Artifact Registry; don't resolve the mutable tag again as a deploy input.
5. Inspect image configuration by **digest**, without running it. With an approved [`crane` client](https://github.com/google/go-containerregistry/blob/main/cmd/crane/doc/crane_config.md) and an already-authorized registry read credential helper, the following read-only check fetches the Linux/amd64 image config without a Docker daemon and displays only a boolean. Set `IMAGE_REF` to the complete `IMAGE@sha256:DIGEST` above. Use a shell with `pipefail`, and do not print the complete image config.

   ```bash
   set -o pipefail
   crane config --platform linux/amd64 "$IMAGE_REF" |
     jq -e '.config.Entrypoint == ["/cnb/process/web"]'
   ```

   Stop if the command fails or the expected entrypoint is absent. Also compare any image `Cmd` privately to the authorized record. The image configuration check verifies the launcher; it does not prove that the configured Uvicorn process started. Verify that at runtime and confirm the revision has no command/args override. Save the verified digest privately with the source record.

## 4. Deploy the immutable image to private Cloud Run

**Before deploying an existing service**, verify the Invoker IAM check is enabled and review effective invocation policy. Check the service and applicable project, folder, and organization policies for any role containing `run.routes.invoke`, including custom roles, conditions that might allow the target request, and direct or nested group membership. Confirm the owner is authorized and there is no public (`allUsers` or `allAuthenticatedUsers`) or unintended invoker. An empty service policy is not proof: inherited grants can still authorize a caller. Stop if the check is off or you cannot resolve effective access, group membership, or conditions. For a fresh service, check the applicable ancestor policy before creation and keep the Invoker IAM check enabled; do not create a public service or change IAM here.

Record the known-good revision, its tested digest and exact bank pairing, and the current traffic split. For an existing service, review the candidate diff and deploy with **no normal traffic** (for example via `--no-traffic`, or clear **Serve this revision immediately** in the Console); preserve the baseline unless the owner approves a cutover. Check that the applied traffic still points to the intended baseline and not a floating `LATEST` target that could pick up the candidate. A test tag is a routable URL even with 0% normal traffic: use only an approved private tag, never a public test endpoint.

**Attach the approved test tag without moving normal traffic.** If the approved deployment includes the tag, add `--no-traffic --tag="$APPROVED_TAG"` to its `gcloud run deploy` command. If the candidate already exists at 0% normal traffic, confirm the approved tag and exact named `CANDIDATE_REVISION`, then use this tag-only update. Do not reuse a tag already mapped to another revision unless the owner explicitly approved moving it.

```sh
gcloud run services update-traffic lab-and-logic \
  --project=lab-and-logic-dev --region=us-central1 \
  --update-tags="${APPROVED_TAG}=${CANDIDATE_REVISION}"
```

Do not pass any traffic-allocation flags with that update. After either route, read back the applied traffic status: the named baseline revisions and percentages must be unchanged, the candidate must still have 0% normal traffic, and the tag and its URL must map to the exact named candidate. Confirm that candidate’s digest and private bank pairing before proof. Stop if anything differs.

For a future authorized deployment, use the [Cloud Run container-image deployment flow](https://docs.cloud.google.com/run/docs/deploying) with these inputs. Use **Deploy container** for a new service or **Edit & deploy new revision** for an existing one; do not select any source deployment option. If an existing revision carries overrides, clear them in the proposed template so the new revision uses the image launcher. Leave authentication policies intact.

| Setting | Required for this path |
| --- | --- |
| Target and image | `lab-and-logic` in `lab-and-logic-dev`, `us-central1`; the verified `IMAGE@sha256:DIGEST`, not a tag |
| Access | Private, **Invoker IAM check enabled**; no public access or new IAM bindings |
| Service identity | Existing dedicated runtime reader, using attached-identity ADC; no credentials file or `GOOGLE_APPLICATION_CREDENTIALS` override |
| Variables | `TRIVIA_BANK_BUCKET` (bucket name without `gs://`), `TRIVIA_BANK_OBJECT` (exact object including any prefix), `TRIVIA_BANK_GENERATION` (exact positive decimal generation). Take all three from the approved private handoff and verify that exact generation exists by metadata with an already-authorized identity. Do not publish any of the values. |
| Container | Port 8080 as used in #45; leave **command and arguments unset**. The buildpack launcher passes Cloud Run’s `PORT` to Uvicorn; one worker, no access log. |
| Operating limits | Request-based CPU, 1 vCPU, 512 MiB, 30-second request timeout, revision min 0/max 1 as recorded in #45. Check both revision and service-level settings for conflicting limits. |

After deployment, read back the **applied service, ready revision, and traffic**, not just the request. This can be done in the service and revision views or with `gcloud run services describe` and `gcloud run revisions describe` scoped to the project and region. Treat raw output as private. Compare the digest, runtime identity, exact pin, absent overrides, limits, and traffic target to your plan. Check approved startup logs for Uvicorn listening on `PORT` and a successful probe; save only status categories and timings. In #45 the probe took 9.03 s from instance start; the round-start and first-question calls took 836 ms and 303 ms. These are single-run observations, not scale or latency targets.

**Before sending proof requests**, repeat the same service and effective ancestor policy review, including the Invoker IAM check, roles, conditions, and groups. #45 found no service bindings or folder/organization parent at that time; the project-level roles containing `run.routes.invoke` were held by the owner and the Google-managed Cloud Run service agent only. Verify the current state and stop if it does not meet the pre-deployment checks.

**Choose one proof target.** If the candidate has no normal traffic, read the approved tag and its URL from applied service traffic status (don't construct a URL by hand). Verify the tag maps to the candidate’s exact named revision, then read that revision back and match its digest and complete bank pin against the private handoff. If testing the default service URL, verify its applied traffic targets the intended revision, digest and pin without a split that would make results ambiguous. If you cannot prove the mapping, stop. Don't use an untagged proxy to test a 0%-traffic candidate.

## 5. Verify the backend and record only safe results

Use a private HTTP client on a trusted host and a synthetic display name. Disable trace/verbose logging and response persistence. Do not copy tokens, private URLs carrying identifiers, round IDs, request/response bodies, prompts, choices, or player data into evidence.

For a runnable API walkthrough and the backend test and demo checklist, see the repository’s [private backend game API guide](https://github.com/breierron/kriyastack-trivia/blob/main/docs/game-api-flow.md).

1. **Owner API round:** Use the [authorized Cloud Run developer test path](https://docs.cloud.google.com/run/docs/authenticating/developers#testing). On a supported host, the [loopback proxy](https://docs.cloud.google.com/sdk/gcloud/reference/run/services/proxy) uses the authorized owner's active CLI identity. For a tagged proof target, run `gcloud run services proxy lab-and-logic --project=lab-and-logic-dev --region=us-central1 --tag=APPROVED_TAG --port=8080`, using the verified tag. Omit `--tag` only when intentionally testing the verified default route. Alternatively use the authorized developer HTTP client directly with a valid owner ID token. Don't share or persist the token. Check the following in memory using a synthetic display name:

   | Request | Expected response |
   | --- | --- |
   | `POST /api/v1/rounds` with `displayName` and `difficulty` (for example `Runbook check` and `easy`) | `201`; nonempty `roundId` and `totalQuestions: 5`. Keep `roundId` privately in memory and send it as `X-Round-ID` on each follow-up. |
   | `GET /api/v1/rounds/current-question` before each answer | `200`; `state: active`, the expected `questionNumber`, `totalQuestions: 5`, and a `questionId` plus `choices[].choiceId` values. |
   | `PUT /api/v1/rounds/answers/{questionId}` with one offered `choiceId` | `200`; matching `questionId`, `answeredCount` increments to 5, and `state` is `active` after the first four answers and `complete` after the fifth. |
   | `GET /api/v1/rounds/result` after five answers | `200`; `totalQuestions: 5` and a `correctCount` from 0 to 5. |

2. **Anonymous denial:** Send the same valid round-start request directly to the **same proof target** (the verified tag URL or default service URL), not through the authenticated proxy. Send no credentials or cookies. Expect platform HTTP `403` as in #45, not an application rejection.
3. **Signed-in non-owner denial:** In an independently authorized test context, use an existing identity confirmed to lack `run.routes.invoke`. Send the same request directly to the same URL with a fresh, valid Cloud Run **ID token** for that identity and target, not an access token or the owner's proxy. For audience-bound tokens using the default Cloud Run audience, use the service URL as audience even when requesting its traffic-tag URL; see [Cloud Run audience guidance](https://docs.cloud.google.com/run/docs/authenticating/service-to-service). Expect platform authorization denial. An expired, malformed, missing, or wrong-audience token, or an app-level rejection, does not prove signed-in non-owner denial. If a valid non-owner test context isn't available, record the check as blocked, not passed; don't add a grant.
4. **Pinned bank read:** Verify the exact generation exists by metadata, the ready revision has that exact private pin and the attached reader, and no credential override is set. Verify the reviewed loader selects that generation with a generation-match precondition and no fallback. A successful first valid round on the new revision is functional evidence that it loaded the configured snapshot through ADC. It is not an independent Storage Data Read event or a read count. #45 had no separate Data Read audit evidence; #23 had automated cache reuse evidence but no live read counts. Don't enable audit logging, download bank contents, or perform a write probe to fill that gap under #43.
5. **Record:** Privately retain revision, image digest, exact source and bank pairings, and rollback target. Share only statuses, safe failure categories, and timings. For owner GUI play and replay, use the [owner-only local proxy/relay instructions](https://github.com/breierron/kriyastack-trivia#play-through-the-private-cloud-run-proxy-owner-only); the browser never receives a Google credential. A passing candidate check is not authorization to change normal traffic. At an owner-approved cutover, assign only the approved percentages to explicit named revisions (`--to-revisions`, not `LATEST`, `--to-latest`, or a tag). Read back traffic and repeat the access and owner-round checks on the intended default route.

### What was previously verified

- [#45](https://github.com/breierron/kriyastack-trivia/issues/45#issuecomment-7900213703): exact staged source generation, direct regional build, successful digest/launcher deployment, private IAM readback, owner five-question API round, anonymous platform `403`, and functional pinned-bank read. Signed-in non-owner denial was deferred at that point.
- [#23 recovery and rollback](https://github.com/breierron/kriyastack-trivia/issues/23#issuecomment-7900419134): a private tagged candidate with 0% normal traffic returned `503 BANK_UNAVAILABLE` for an absent generation without fallback; an old round returned `404 ROUND_UNAVAILABLE` after revision change, and a fresh round succeeded. The original verified revision and exact bank pairing were restored at 100%; owner play and anonymous denial were rechecked. This was an isolated exercise, not a step to repeat in the documentation walkthrough.
- [#23 owner confirmation](https://github.com/breierron/kriyastack-trivia/issues/23#issuecomment-7927873712): full local GUI round and replay, another round after the same proxy had run at least 60 minutes without restarting it or signing in again, signed-in non-owner denial without a new grant, live browser/proxy/relay privacy checks, and the US$5/month alerts-only budget. Live Storage read counts were unavailable; the owner accepted that limit.
- **#43 documentation validation:** The [runbook Issue](https://github.com/breierron/kriyastack-trivia/issues/43) tracks the written walkthrough and permissions review separately from the live operating evidence above. The written walkthrough does not rerun the deployment or game checks.

## 6. Stop and diagnose failures

| Symptom | What to check before proceeding |
| --- | --- |
| Archive missing or build denied | Verify project/location, exact generation, caller’s build creation and `actAs` permissions, the builder’s staging read, Logs Writer, and repository Writer at their intended scopes. Do not expand access. The [failed source-deploy retry](https://github.com/breierron/kriyastack-trivia/issues/45#issuecomment-7868137949) copied the archive into a separate Cloud Run-managed source bucket, where the builder’s approved bucket grant did not apply. This is why the runbook submits directly to Cloud Build. |
| Container does not listen, exit 127, or startup probe fails | Inspect the candidate’s digest, launcher, build-time `GOOGLE_ENTRYPOINT`, actual command/args, and `PORT`. [#21’s initial failure](https://github.com/breierron/kriyastack-trivia/issues/21#issuecomment-7850964501) reported `python: not found`; #45 verified correction with the Uvicorn launcher, not the original root cause. Don’t patch in a runtime command override. |
| Owner gets platform denial or anonymous/non-owner succeeds | Check endpoint, active test identity, Invoker IAM check, direct and inherited effective policy, and whether the test unintentionally used an authenticated proxy. Stop; don’t disable authentication or add a grant to make the test pass. |
| `503 BANK_UNAVAILABLE` | Check exact generation existence, runtime identity and scoped read access, credential overrides, and sanitized bank-failure categories. Do not switch to `latest`, substitute another bank, expose the pin, or change IAM. |
| `404 ROUND_UNAVAILABLE` after an instance or revision change | A round is in memory; start a fresh round. Do not replay old identifiers against a new instance. |

### If authorized, roll back to the known-good revision

1. If the failed candidate has no normal traffic, leave the baseline in place and contain any candidate tag only under the approved procedure. If rollback is needed, privately confirm that the named known-good revision still exists and is ready, its digest, dedicated identity, and exact bank bucket/object/generation match the tested pairing, and that generation is still present. Recheck private IAM and confirm the approved rollback target and allocation. Cloud Run does not re-run the deployment checks or validate the bank before redirecting traffic.
2. For an approved rollback to 100% on one revision, use **Cloud Run → Services → service → Revision history → Manage traffic → Send all traffic to one revision**, select that exact revision, and save. Or use the [documented named-revision command](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration#rollback) with `KNOWN_GOOD_REVISION` set to the exact approved revision, not `LATEST` or a tag:

   ```sh
   gcloud run services update-traffic lab-and-logic \
     --project=lab-and-logic-dev --region=us-central1 \
     --to-revisions="${KNOWN_GOOD_REVISION}=100"
   ```

3. Wait for applied traffic to converge; read back the named revision at 100%, and recheck the digest, bank pairing, and private settings. On the restored **default service URL**, confirm a full owner round and direct anonymous platform denial again. Follow the [#23 restore record](https://github.com/breierron/kriyastack-trivia/issues/23#issuecomment-7900419134) for the observed outcome, not as permission to repeat its fault drill.
4. If there is no verified revision, or the pairing or access checks fail, stop and follow the owner’s containment direction. Do not improvise a fallback or delete resources without authorization.
