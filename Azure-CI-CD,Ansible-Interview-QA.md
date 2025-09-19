
---

## **1. What is CI/CD in Azure DevOps?**

### Explanation:

* **CI (Continuous Integration):** Developers frequently merge their code into a shared repo. Each commit triggers automated builds and tests, ensuring integration issues are detected early.
* **CD (Continuous Delivery/Deployment):**

  * **Delivery:** The application is automatically packaged and made ready for deployment (but manual approval before release).
  * **Deployment:** Fully automated release to environments (e.g., Dev, QA, Prod).

In **Azure DevOps**, CI/CD is implemented via **Pipelines**:

* **Build Pipeline (CI):** Compiles, tests, packages the app.
* **Release Pipeline (CD):** Deploys the packaged app to environments (App Service, AKS, VM, etc.).

### Practical Example:

* Developer commits code → Git repo in **Azure Repos**.
* Pipeline triggers:

  * Build (compile + run unit tests + generate artifact).
  * Release (deploy artifact to Azure App Service).

---

## **2. Explain the difference between a Build Pipeline and Release Pipeline.**

### Explanation:

* **Build Pipeline (CI):**

  * Focused on compiling, testing, packaging code.
  * Produces **artifacts** (e.g., `.jar`, `.zip`, `.dll`, Docker images).
* **Release Pipeline (CD):**

  * Focused on **deployment** to environments.
  * Uses build artifacts to deploy across **Dev → QA → Prod** with approvals.

### Example:

* Build pipeline produces `myapp.jar`.
* Release pipeline takes `myapp.jar` → Deploys to Azure App Service in staging → manual approval → production.

---

## **3. How do you configure a build pipeline for a Java application in Azure DevOps?**

### Steps:

1. Push Java app to **Azure Repos (Git)** or GitHub.
2. In **Azure DevOps → Pipelines → New Pipeline**.
3. Choose source repo.
4. Use **Maven/Gradle tasks** in YAML or classic editor.

### Example YAML (Maven):

```yaml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - task: Maven@3
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean install'
  - task: PublishBuildArtifacts@1
    inputs:
      PathtoPublish: 'target/*.jar'
      ArtifactName: 'drop'
```

This pipeline:

* Runs `mvn clean install`.
* Publishes `target/myapp.jar` as an artifact.

---

## **4. What build tools do you use for Java in Azure CI/CD?**

### Tools:

* **Maven:** Uses `pom.xml` for dependencies, builds `.jar` or `.war`.
* **Gradle:** Uses `build.gradle`, supports Groovy/Kotlin DSL.
* **Ant (legacy):** Less common but still supported.

👉 In Azure DevOps, most Java projects use **Maven or Gradle**.

---

## **5. How do you publish build artifacts in Azure DevOps?**

### Explanation:

* **Artifacts** = compiled outputs (jar, dll, zip).
* Used for deployments in release pipelines.

### Example (YAML):

```yaml
- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: 'target/*.jar'
    ArtifactName: 'drop'
    publishLocation: 'Container'
```

👉 Artifact appears under **Pipelines → Runs → Artifacts**.

---

## **6. What is the purpose of pom.xml in a Java project?**

### Explanation:

* **pom.xml** = Project Object Model file for Maven.
* Defines:

  * Project structure.
  * Dependencies (JARs).
  * Build plugins (compiler, test frameworks).
  * Packaging (jar/war).

### Example (snippet):

```xml
<project>
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.esoftsol</groupId>
  <artifactId>myapp</artifactId>
  <version>1.0.0</version>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
  </dependencies>
</project>
```

---

## **7. How do you build and deploy a .NET Core application in Azure?**

### Steps:

1. Push code to Azure Repos.
2. Build pipeline:

   ```yaml
   trigger:
     - main

   pool:
     vmImage: 'windows-latest'

   steps:
     - task: UseDotNet@2
       inputs:
         packageType: 'sdk'
         version: '6.x'

     - script: dotnet build --configuration Release
       displayName: 'Build Project'

     - script: dotnet test --configuration Release
       displayName: 'Run Tests'

     - task: PublishBuildArtifacts@1
       inputs:
         PathtoPublish: 'bin/Release/net6.0/publish'
         ArtifactName: 'drop'
   ```
3. Release pipeline:

   * Use **Azure App Service Deploy task**.
   * Point it to published artifact.

---

## **8. Explain the role of package.json in a NodeJS project.**

### Explanation:

* Defines project metadata, scripts, and dependencies.
* Similar to **pom.xml** (Maven) or **.csproj** (.NET).

### Example:

```json
{
  "name": "nodeapp",
  "version": "1.0.0",
  "scripts": {
    "start": "node app.js",
    "test": "jest"
  },
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

👉 In CI/CD:

* `npm install` installs dependencies.
* `npm run build/test` executes scripts.

---

## **9. What is the difference between Hosted and Self-hosted Agents in Azure?**

### Hosted Agent:

* Provided by Microsoft.
* Pre-installed tools (Maven, .NET, Node, Docker).
* Ephemeral VM (new for every pipeline run).
* **Free usage up to parallel limits**.

### Self-hosted Agent:

* Runs on your own VM/server.
* Custom tools/environment.
* Good for:

  * On-prem resources.
  * Heavy builds (long cache).
  * Security compliance.

👉 Example:

* **Hosted:** Use `pool: vmImage: 'ubuntu-latest'`.
* **Self-hosted:** Install agent on a Linux/Windows VM → register in DevOps org.

---

## **10. How do you configure YAML pipelines for builds?**

### Steps:

1. In repo, create file `.azure-pipelines.yml`.
2. Define:

   * **Triggers** (branches).
   * **Pool** (agent type).
   * **Steps** (build, test, publish).
3. Commit → Pipeline auto-triggers.

### Example:

```yaml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - script: echo "Running Build Pipeline"
  - task: NodeTool@0
    inputs:
      versionSpec: '18.x'
  - script: |
      npm install
      npm test
```

👉 This pipeline:

* Runs on every commit to `main`.
* Installs Node.js.
* Runs tests via `npm`.

---



---

# 11. How do you integrate SonarQube code analysis in Azure Pipelines?

**Explanation (conceptual)**
SonarQube analyzes source code for bugs, vulnerabilities, code smells and reports a *quality gate* outcome. In Azure Pipelines you typically: (A) configure a SonarQube server/service connection, (B) run a Prepare step that injects Sonar settings, (C) run your normal build (or sonar scanner), and (D) publish the SonarQube analysis/quality gate result. Azure DevOps provides SonarQube tasks (Prepare → Analyse → Publish) and you can also run the scanner through the build tool (Maven/Gradle/MSBuild). ([Microsoft Learn][1])

**Practical example (Maven, YAML)**

```yaml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

steps:
- task: SonarQubePrepare@5
  inputs:
    SonarQube: 'SonarQubeServiceConnection'   # create this under Project Settings -> Service connections
    scannerMode: 'Other'                      # 'Other' for Maven/Gradle CLI mode
    extraProperties: |
      sonar.projectKey=myorg_myapp
      sonar.projectName=MyApp
      sonar.java.binaries=target

- task: Maven@3
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'clean verify sonar:sonar'
    options: '-Dsonar.login=$(SONAR_TOKEN)'

- task: SonarQubePublish@5
  inputs:
    pollingTimeoutSec: '300'  # wait for Quality Gate
```

**Notes & tips**

* Create a **SonarQube service connection** in Azure DevOps and store a token securely (pipeline variable or Key Vault). ([Microsoft Learn][1])
* For .NET use `SonarQubePrepare` with `scannerMode: MSBuild` and run `dotnet build` and `dotnet sonarscanner end`.
* Use the SonarQube Quality Gate in the pipeline to *fail the pipeline* on low quality.

---

# 12. How do you optimize pipeline performance for large builds?

**Explanation (conceptual)**
Large builds are slow due to repeated dependency downloads, full rebuilds, heavy tests, sequential steps, and underpowered agents. Main optimization levers are:

* **Caching dependencies** (npm, Maven, NuGet, pip, Gradle).
* **Incremental builds** (only rebuild changed modules).
* **Parallelization** (parallel jobs/stages/ test shards).
* **Artifact re-use** (publish intermediate artifacts and reuse across stages/pipelines).
* **Right-sizing agents** (self-hosted powerful machines or dedicated runners).
* **Avoid unnecessary tasks** (skip long integration tests in PR builds). ([Microsoft Learn][2])

**Practical examples**

1. **Cache npm packages (YAML)**

```yaml
steps:
- task: Cache@2
  inputs:
    key: 'npm | "$(Agent.OS)" | package-lock.json'
    path: ~/.npm
- script: npm ci
```

2. **Cache Maven repository**

```yaml
- task: Cache@2
  inputs:
    key: 'maven | "$(Agent.OS)" | **/pom.xml'
    path: ~/.m2/repository
- task: Maven@3
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'package'
```

3. **Parallelize tests (example)**

```yaml
jobs:
- job: Tests_Part1
  steps:
    - script: ./gradlew test --tests 'com.myapp.unit.*'
- job: Tests_Part2
  steps:
    - script: ./gradlew test --tests 'com.myapp.integration.*'
```

4. **Re-use build outputs across stages**

* Publish pipeline artifact in Build stage and `download: current` in Deploy stage instead of rebuilding. ([Microsoft Learn][3])

**Tips**

* Use lockfiles (`package-lock.json`, `pom.xml` + dependency lock plugins) so cache keys are stable and reliable. ([Microsoft Learn][4])
* Use hosted caches and artifacts (PublishPipelineArtifact is faster than classic PublishBuildArtifacts for pipelines). ([Microsoft Learn][5])

---

# 13. Explain artifact staging in Azure DevOps pipelines

**Explanation (conceptual)**
Artifact staging is the pattern of copying build outputs to a well-known folder (`$(Build.ArtifactStagingDirectory)`), then publishing those contents as pipeline/build artifacts. Artifacts are the package you deploy to later stages/environments or that other pipelines consume. Azure provides `PublishPipelineArtifact` (recommended) and `PublishBuildArtifacts` (legacy). The staging directory is cleaned each build — copy what you want to keep into it before publishing. ([Microsoft Learn][6])

**Practical example (YAML)**

```yaml
steps:
- script: dotnet publish -c Release -o $(Build.ArtifactStagingDirectory)/webapp
  displayName: 'Publish to staging directory'

- task: PublishPipelineArtifact@1
  inputs:
    targetPath: '$(Build.ArtifactStagingDirectory)/webapp'
    artifact: 'webapp'
```

**Notes**

* Use `PublishPipelineArtifact` for cross-stage downloads and better performance. Use `DownloadPipelineArtifact` in downstream stages. ([Microsoft Learn][3])

---

# 14. How do you handle multi-stage pipelines?

**Explanation (conceptual)**
A multi-stage YAML pipeline lets you model CI/CD as multiple **stages** (Build → Test → Deploy → Release). Each stage contains jobs and steps; stages can depend on one another, share artifacts, and be gated with conditions or approvals. Use `publish`/`download` pipeline artifact to pass outputs between stages. For deployments, use `deployment` jobs and `environment` to get environment-specific checks and approvals; Azure supports deployment strategies such as `runOnce`, `rolling`, and `canary`. ([Microsoft Learn][7])

**Practical example (multi-stage YAML)**

```yaml
name: $(Date:yyyyMMdd)$(Rev:.r)

stages:
- stage: Build
  jobs:
  - job: BuildJob
    pool: { vmImage: 'ubuntu-latest' }
    steps:
    - script: mvn -B -DskipTests package
    - task: PublishPipelineArtifact@1
      inputs:
        targetPath: 'target/*.jar'
        artifact: 'app-drop'

- stage: Test
  dependsOn: Build
  jobs:
  - job: UnitTests
    steps:
    - task: DownloadPipelineArtifact@2
      inputs:
        artifact: 'app-drop'
    - script: mvn -B test

- stage: Deploy
  dependsOn: Test
  jobs:
  - deployment: DeployWeb
    environment: 'staging'         # environment allows checks/approvals
    pool: { vmImage: 'ubuntu-latest' }
    strategy:
      runOnce:
        deploy:
          steps:
          - task: DownloadPipelineArtifact@2
            inputs:
              artifact: 'app-drop'
          - script: |
              echo Deploying to staging...
```

**Tips**

* Use templates to reuse stage/job definitions across repositories.
* Use `environment` resources to attach checks, approvals, and resource-specific permissions.

---

# 15. How do you implement approvals in Azure release pipelines?

**Explanation (conceptual)**
Two flavors:

* **Classic release pipelines:** built-in pre-deployment and post-deployment approvals per stage (configurable approvers & timeouts).
* **Multi-stage YAML pipelines:** use **Environments → Approvals & checks** to require manual approvers (or other checks like gates, REST checks) before a stage that targets that environment can run. Approvals are configured in the Azure DevOps UI (environment-level). You can also use the `ManualValidation@0` task inside a job for a manual pause in YAML when you need pipeline-level manual intervention. ([Microsoft Learn][8])

**Practical steps (YAML + UI)**

1. In YAML, target an `environment` in a `deployment` job:

```yaml
- deployment: DeployProd
  environment: 'prod'        # create this environment in Azure DevOps first
  strategy:
    runOnce:
      deploy:
        steps:
          - script: echo "Deploying to prod..."
```

2. In Azure DevOps UI: *Pipelines → Environments → prod → Approvals and checks → + → Approvals* → add approvers and timeout. Now every run that reaches this environment waits for approval. ([Microsoft Learn][9])

**Tips**

* For ad-hoc manual pauses in YAML (without environment-level approvers), use `ManualValidation@0` but prefer environment approvals for centralized control. ([Stack Overflow][10])

---

# 16. How do you configure pipeline caching in Azure DevOps?

**Explanation (conceptual)**
Azure Pipelines provides a **Cache** task (`Cache@2`) to persist files (dependency caches, build outputs) between runs. You supply a **key** (often based on lockfile hash) so the cache is deterministic and a `path` for where to store/restore. Use restore keys and partial keys to tolerate minor changes. For specific package systems there are recommended patterns (npm package-lock, Maven pom hash or lock, NuGet packages). ([Microsoft Learn][11])

**Practical examples**

* **npm caching**

```yaml
- task: Cache@2
  inputs:
    key: 'npm | "$(Agent.OS)" | package-lock.json'
    restoreKeys: |
      npm | "$(Agent.OS)"
    path: ~/.npm
- script: npm ci
```

* **Maven caching**

```yaml
- task: Cache@2
  inputs:
    key: 'maven | "$(Agent.OS)" | **/pom.xml'
    path: $(MAVEN_USER_HOME)/repository  # typically ~/.m2/repository
- task: Maven@3
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'package'
```

**Tips**

* Use a *lockfile* to derive cache key (package-lock.json, packages.lock.json, etc.). If you change dependencies, cache key changes and cache is rebuilt. ([Microsoft Learn][4])
* Keep cache size reasonable — caching huge binaries can be counterproductive.

---

# 17. How do you secure secrets in CI/CD pipelines?

**Explanation (high-level)**
Never store secrets in plain text in repo or logs. Azure DevOps provides:

* **Secret variables** (pipeline variables marked secret), which are encrypted and masked.
* **Variable groups** (Library) with ACLs and secret variables.
* **Azure Key Vault** integration (link a variable group to Key Vault, or use `AzureKeyVault@2` task).
* **Secure files** for certificates/key files. Limit pipeline and group permissions and use service principals with least privilege. Avoid printing secrets in logs. ([Microsoft Learn][12])

**Practical examples**

1. **Secret variable in pipeline (UI)**

   * Pipelines → Edit → Variables → Add → toggle **Keep this value secret**.

2. **Link a Variable Group to Azure Key Vault (UI)**

   * Pipelines → Library → + Variable group → enable *Link secrets from an Azure Key Vault* → choose service connection and Key Vault. Use that group in YAML:

```yaml
variables:
- group: 'prod-secrets'   # contains variables mapped from Key Vault
steps:
- script: echo "Using secret DB conn string"
  env:
    DB_CONN: $(DB_CONNECTION_STRING)   # masked in logs
```

3. **Fetch secrets at runtime (AzureKeyVault task)**

```yaml
- task: AzureKeyVault@2
  inputs:
    connectedServiceName: 'MyAzureServiceConnection'
    keyVaultName: 'my-keyvault'
    secretsFilter: 'DB_PASSWORD,API_KEY'
    runAsPreJob: true
```

**Tips**

* Use **Managed Identities** / service principal with minimal Key Vault access (Get & List).
* Audit usage of secrets and rotate them periodically. ([Microsoft Learn][13])

---

# 18. How would you handle versioning of build artifacts?

**Explanation (conceptual)**
Use a consistent versioning scheme (Semantic Versioning is common). Options to produce artifact versions:

* Use `name:` at top of YAML to define pipeline run/build number (date + revision, or semantic-like).
* Use the `##vso[build.updatebuildnumber]` logging command inside a step to set `Build.BuildNumber`.
* Use Git tags or `gitversion` to automatically derive semver from Git. Always stamp artifacts (filenames, metadata) with the version. ([Microsoft Learn][14])

**Practical examples**

1. **Set pipeline run number in YAML**

```yaml
name: '1.2.$(Date:yyyyMMdd)$(Rev:.r)'   # run/build number shown in UI
```

2. **Update build number dynamically during the run**

```yaml
steps:
- script: |
    VERSION="1.2.$(Build.BuildId)"
    echo "##vso[build.updatebuildnumber]$VERSION"
  displayName: 'Set build number'
```

3. **Tagging Git and stamping artifact**

```yaml
- script: |
    git tag v$(Build.BuildNumber)
    git push origin refs/tags/v$(Build.BuildNumber)
- task: PublishPipelineArtifact@1
  inputs:
    targetPath: 'dist/'
    artifact: 'myapp-$(Build.BuildNumber)'
```

**Tips**

* Prefer **semantic versions** for public release artifacts. Use internal build numbers (BuildId) for uniqueness.
* Keep the version visible in binary metadata (assembly version, JAR manifest, package.json).

---

# 19. How do you integrate Azure Key Vault with pipelines?

**Explanation (conceptual)**
Two common integrations:

* **Link a Variable Group to Azure Key Vault** — map Key Vault secret names to variables in a variable group; when pipeline runs that group fetches secret values at runtime.
* **Use AzureKeyVault\@2 task** in a job to pull secrets and set them as pipeline variables. Both require an Azure service connection (service principal) with `get` & `list` permissions to the Key Vault. ([Microsoft Learn][15])

**Practical example (YAML)**

1. **Using the Azure Key Vault task**

```yaml
steps:
- task: AzureKeyVault@2
  inputs:
    connectedServiceName: 'MyAzureServiceConnection'
    keyVaultName: 'my-keyvault'
    secretsFilter: 'DB_USER,DB_PASSWORD'   # comma-separated
    runAsPreJob: true
- script: |
    echo "DB user is $(DB_USER)"
    # DB_PASSWORD is available but won't be printed (masked)
```

2. **Using a variable group linked to Key Vault (YAML usage)**

* Create the variable group in the Azure DevOps UI and link it to Key Vault.
* Reference it in YAML:

```yaml
variables:
- group: 'kv-prod-secrets'
steps:
- script: echo "Connecting to DB with $(DB_USER)"    # value injected at runtime
```

**Tips**

* Prefer variable group + Key Vault mapping for reusability. Use `AzureKeyVault@2` when you need to selectively fetch secrets in specific jobs. ([Microsoft Learn][16])

---

# 20. How do you implement rollback strategies in Azure deployments?

**Explanation (conceptual)**
Implement rollbacks that minimize downtime and blast radius. Common strategies:

* **Blue-Green / Slot swap** (Azure App Service): deploy to a staging slot, run smoke tests, swap to production — swap back to rollback. ([Microsoft Learn][17])
* **Canary releases**: shift a fraction of traffic to new version, monitor, then promote or rollback. Azure Pipelines supports `canary` strategy for deployment jobs (useful for AKS/Kubernetes). ([Microsoft Learn][18])
* **Rolling updates** with health checks: update pods/instances gradually and automatically stop/rollback on unhealthy signals.
* **Immutable releases / versioned endpoints**: keep old versions live and switch traffic (feature flags or load balancer) to rollback quickly.
* Also implement **automated health checks and monitoring** to trigger rollback (pipeline gates or script that evaluates telemetry).

**Practical examples**

1. **App Service slot + swap (YAML)**

```yaml
- task: AzureWebApp@1
  inputs:
    azureSubscription: 'MyAzureSub'
    appName: 'myapp-staging'
    package: '$(Pipeline.Workspace)/drop/myapp.zip'

# After smoke tests succeed, swap staging -> production
- task: AzureCLI@2
  inputs:
    azureSubscription: 'MyAzureSub'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      az webapp deployment slot swap --name myapp --resource-group MyRG --slot staging
```

If issues occur after swap you can swap back or re-deploy previous slot.

2. **Kubernetes canary deployment (YAML skeleton)**

```yaml
- deployment: CanaryDeploy
  environment: 'aks-prod'
  strategy:
    canary:
      increments: [10, 30, 100]
      healthChecks:
        # hooks to run validation
      deploy:
        steps:
        - script: kubectl apply -f k8s/manifest.yaml
      routeTraffic:
        steps:
        - script: echo "Route 10% to canary"
      postRouteTraffic:
        steps:
        - script: echo "Monitor metrics, approve next increment"
```

If health checks fail at any increment, the pipeline can stop and you can `kubectl rollout undo`:

```bash
kubectl rollout undo deployment/my-deployment
```

**Tips**

* Combine **feature flags** (for business-level toggle) with canary/blue-green to reduce risk.
* Automate health checks (synthetic tests, error rate, latency, logs) and decide rollback/promotion rules.
* Document and rehearse rollback steps and automate them where possible.

---

## Final quick checklist (practical playbook)

* SonarQube: add Prepare → Build/Analyze → Publish tasks; fail on Quality Gate. ([Microsoft Learn][1])
* Performance: cache deps, parallelize tests, use self-hosted powerful agents when needed. ([Microsoft Learn][11])
* Artifacts: copy to `$(Build.ArtifactStagingDirectory)` → `PublishPipelineArtifact`. ([Microsoft Learn][6])
* Approvals: use environment-level **Approvals & checks** for YAML multi-stage pipelines. ([Microsoft Learn][19])
* Secrets: use variable groups + Key Vault or `AzureKeyVault@2`; mark pipeline variables secret. ([Microsoft Learn][13])
* Rollback: blue-green/slot swap, canary strategies, and Kubernetes rollbacks — automate health checks and rollback commands. ([Microsoft Learn][17])

---

If you want, I can:

* Convert any of the sample snippets into a ready-to-run pipeline for your repo (Java/.NET/Node).
* Produce a short checklist that you can paste into your runbook for rollback/playbook automation.

Which one should I generate first?

[1]: https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/sonar-qube-prepare-v5?view=azure-pipelines&utm_source=chatgpt.com "Prepare Analysis Configuration v5 task"
[2]: https://learn.microsoft.com/en-us/azure/devops/pipelines/release/caching?view=azure-devops&utm_source=chatgpt.com "Pipeline caching - Azure Pipelines"
[3]: https://learn.microsoft.com/en-us/azure/devops/pipelines/artifacts/pipeline-artifacts?view=azure-devops&utm_source=chatgpt.com "Publish and download pipeline artifacts - Azure"
[4]: https://learn.microsoft.com/en-us/azure/devops/pipelines/artifacts/caching-nuget?view=azure-devops&utm_source=chatgpt.com "Cache NuGet packages - Azure Pipelines"
[5]: https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/publish-build-artifacts-v1?view=azure-pipelines&utm_source=chatgpt.com "PublishBuildArtifacts@1 - Publish build artifacts v1 task"
[6]: https://learn.microsoft.com/en-us/azure/devops/pipelines/artifacts/build-artifacts?view=azure-devops&utm_source=chatgpt.com "Publish and download build artifacts - Azure Pipelines"
[7]: https://learn.microsoft.com/en-us/azure/devops/pipelines/process/create-multistage-pipeline?view=azure-devops&utm_source=chatgpt.com "Tutorial: Create a multistage pipeline with Azure DevOps"
[8]: https://learn.microsoft.com/en-us/azure/devops/pipelines/release/approvals/approvals?view=azure-devops&utm_source=chatgpt.com "Control deployments with release approvals - Azure ..."
[9]: https://learn.microsoft.com/en-us/azure/devops/pipelines/process/environments?view=azure-devops&utm_source=chatgpt.com "Create and target Azure DevOps environments for pipelines"
[10]: https://stackoverflow.com/questions/78640907/pre-deploy-approvals-in-azure-devops-yaml-pipeline?utm_source=chatgpt.com "Pre-deploy approvals in Azure Devops YAML pipeline"
[11]: https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/cache-v2?view=azure-pipelines&utm_source=chatgpt.com "Cache@2 - Cache v2 task"
[12]: https://learn.microsoft.com/en-us/azure/devops/pipelines/security/secrets?view=azure-devops&utm_source=chatgpt.com "Secrets in Azure Pipelines"
[13]: https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/azure-key-vault-v2?view=azure-pipelines&utm_source=chatgpt.com "AzureKeyVault@2 - Azure Key Vault v2 task - Microsoft Learn"
[14]: https://learn.microsoft.com/en-us/azure/devops/pipelines/process/run-number?view=azure-devops&utm_source=chatgpt.com "Run and build numbers - Azure Pipelines"
[15]: https://learn.microsoft.com/en-us/azure/devops/pipelines/library/link-variable-groups-to-key-vaults?view=azure-devops&utm_source=chatgpt.com "Link a variable group to secrets in Azure Key Vault - Microsoft Learn"
[16]: https://learn.microsoft.com/en-us/azure/devops/pipelines/release/key-vault-in-own-project?view=azure-devops&utm_source=chatgpt.com "Use Azure Key Vault secrets in your Pipeline - Microsoft Learn"
[17]: https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots?utm_source=chatgpt.com "Set Up Staging Environments - Azure App Service"
[18]: https://learn.microsoft.com/en-us/azure/devops/pipelines/ecosystems/kubernetes/canary-demo?view=azure-devops&utm_source=chatgpt.com "Tutorial: Use a canary deployment strategy for Kubernetes"
[19]: https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals?view=azure-devops&utm_source=chatgpt.com "Pipeline deployment approvals - Azure ..."



---

# 21. Java app with Maven dependencies failing due to missing artifacts — how to fix it

**Explanation / root causes**

* Missing artifacts usually mean: dependency coordinates are wrong (groupId/artifactId/version), repository not reachable/blocked, artifacts removed from central, local cache corrupted, or credentials required for private repo.
* Fix requires checking coordinates, repository configuration (settings.xml), network access, and local cache.

**Practical steps**

1. Reproduce locally: `mvn -X clean package` to see detailed error and which artifact is missing.
2. Verify dependency coordinates in `pom.xml`.
3. Check repository availability:

   * If using Maven Central, try `curl`/browser to the URL: `https://repo1.maven.org/maven2/<path>`
4. Check `~/.m2/settings.xml` for mirrors or credentials (private Nexus/Artifactory).
5. Clear local cache for that artifact:
   `rm -rf ~/.m2/repository/<groupId path>/<artifactId>/<version>`
6. If CI agent uses a proxy or corporate repo, ensure settings.xml is deployed to the build agent or pipeline and contains the same mirror/credentials.
7. If artifact is in private repo, ensure pipeline has service connection / credentials (username/password or token).

**Example fixes**

* Add a private repo to `pom.xml` or `settings.xml`:

```xml
<!-- settings.xml snippet for server credentials -->
<servers>
  <server>
    <id>company-nexus</id>
    <username>${env.NEXUS_USER}</username>
    <password>${env.NEXUS_PASS}</password>
  </server>
</servers>
<mirrors>
  <mirror>
    <id>nexus</id>
    <mirrorOf>*</mirrorOf>
    <url>https://nexus.company.com/repository/maven-public/</url>
  </mirror>
</mirrors>
```

* Azure Pipelines task using service connection + settings file:

```yaml
- task: Maven@3
  inputs:
    mavenPomFile: 'pom.xml'
    mavenOptions: '-s $(Build.SourcesDirectory)/maven-settings.xml'
    goals: 'clean package'
```

* If artifact was deleted, restore or rebuild and publish to your internal repo: `mvn deploy` (with proper distributionManagement).

---

# 22. .NET build failing only on the build agent, not locally — how to troubleshoot

**Explanation / common causes**

* Environment difference (SDK/runtime versions).
* Missing workloads or NuGet feeds credentials.
* File encoding/line endings or case-sensitive filesystem issues.
* Agent capabilities (missing tools), PATH differences.
* Cached intermediate artifacts or locked files.

**Troubleshooting checklist**

1. Reproduce on agent: enable detailed logs in pipeline: `dotnet build -v diag` or MSBuild `/v:diag`.
2. Check installed SDKs on agent: `dotnet --info` (on hosted agent use task to print).
3. Compare `global.json` (if present) with agent SDKs — ensure correct SDK version is available or add `UseDotNet` task to install:

```yaml
- task: UseDotNet@2
  inputs:
    packageType: 'sdk'
    version: '7.0.x'   # match your project
```

4. Check NuGet sources and credentials. For private feeds use `NuGetAuthenticate@0` or `DotNetCoreCLI` restore with feed credentials:

```yaml
- task: NuGetCommand@2
  inputs:
    restoreSolution: '**/*.sln'
    feedsToUse: 'select'
    vstsFeed: 'your-feed-id'
```

5. Check build agent OS differences: path length, case sensitivity (Linux agent vs Windows local).
6. Confirm MSBuild configuration: custom targets or tasks that rely on tools present locally.
7. Inspect file permissions, long path issues, or antivirus locking files.

**Concrete example**

* Add explicit SDK installation and NuGet authentication:

```yaml
- task: UseDotNet@2
  inputs:
    version: '7.0.x'
- task: NuGetAuthenticate@1
- task: DotNetCoreCLI@2
  inputs:
    command: 'restore'
    projects: '**/*.sln'
- task: DotNetCoreCLI@2
  inputs:
    command: 'build'
    projects: '**/*.sln'
    arguments: '--configuration Release --verbosity diagnostic'
```

* If error is about missing native tool (e.g., Visual C++ build tools) and agent is hosted Linux — either switch to a Windows agent pool or install required tools on self-hosted agent.

---

# 23. Build & deploy a multi-service NodeJS app — how to structure pipelines

**Explanation / patterns**

* Two common layouts: monorepo (multiple services in one repo) or multi-repo (one repo per service).
* Pipeline per service (recommended): independent build/test/deploy to enable parallelism and fast feedback.
* Shared templates for common steps (lint/test/build) to avoid duplication.
* Use an orchestration pipeline for coordinated releases (if you must deploy many services simultaneously).

**Practical structure**

* For **monorepo**:

  * Root pipeline triggers per-commit, but each job/stage only runs for changed services (use path filters).
  * Use templates: `templates/build-node-service.yaml` and pass `serviceName` and path.
* For **multi-repo**:

  * Each repo has its own pipeline; a release pipeline or GitOps repo handles deployments.

**Example (Azure Pipelines monorepo YAML)**
`azure-pipelines.yml` at repo root:

```yaml
trigger:
  branches: [ main ]
  paths:
    include:
      - 'services/*/**'

stages:
- stage: Build
  jobs:
  - job: Build_ServiceA
    displayName: Build Service A
    condition: |
      or(
        contains(variables['Build.ChangedFiles'], 'services/service-a/'),
        eq(variables['Build.Reason'], 'Manual')
      )
    steps:
      - template: templates/build-node-service.yml
        parameters:
          servicePath: 'services/service-a'
          serviceName: 'service-a'

  - job: Build_ServiceB
    displayName: Build Service B
    condition: |
      contains(variables['Build.ChangedFiles'], 'services/service-b/')
    steps:
      - template: templates/build-node-service.yml
        parameters:
          servicePath: 'services/service-b'
          serviceName: 'service-b'
```

`templates/build-node-service.yml`:

```yaml
parameters:
  - name: servicePath
    type: string
  - name: serviceName
    type: string

steps:
- task: NodeTool@0
  inputs:
    versionSpec: '18.x'
- script: |
    cd ${{ parameters.servicePath }}
    npm ci
    npm test
    npm run build
  displayName: 'Install, test, build'

- task: PublishBuildArtifacts@1
  inputs:
    pathToPublish: '${{ parameters.servicePath }}/dist'
    artifactName: '${{ parameters.serviceName }}'
```

**Deployment**

* Each service pipeline produces an artifact. Then a deployment pipeline (or GitOps process) deploys artifacts independently to respective environments.

---

# 24. Release pipeline failing intermittently — how to debug

**Explanation / common intermittent causes**

* Network flakiness or transient service outages.
* Race conditions: resources being updated concurrently.
* Timeouts or agent resource exhaustion.
* Non-idempotent scripts or external API rate limits.
* Unreliable test flakiness.

**Debugging approach**

1. Capture reproducible data: timestamped logs, increase verbosity, and retain logs/artifacts for failed runs.
2. Add retry and backoff for transient operations (download, API calls).
3. Add health checks and gating (wait until target is ready).
4. Isolate flaky steps: rerun single stages manually — see if failures correlate with time of day or other deployments.
5. Check infrastructure: agent load, memory, disk, and network.
6. Add idempotency to tasks (check before create) and use locks if required (e.g., file/DB locks).
7. Use feature flags or canary releases to minimize blast radius.

**Practical fixes**

* Example: wrap `kubectl apply` in retry:

```yaml
- script: |
    for i in 1 2 3; do
      kubectl apply -f k8s/manifest.yaml && break
      echo "apply failed, retrying ($i)..."
      sleep $((i * 5))
    done
  displayName: 'kubectl apply with retries'
```

* Increase diagnostic logs:

```yaml
- task: AzureCLI@2
  inputs:
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      set -x
      az webapp deployment slot swap --resource-group rg --name myapp --slot staging --target-slot production
```

* Add artifact retention for debugging:

```yaml
- task: PublishBuildArtifacts@1
  inputs:
    pathToPublish: 'logs/'
    artifactName: 'release-logs'
```

* If intermittent failures map to specific agents, move to a different agent pool or patch the self-hosted agent.

---

# 25. Migrate pipelines from Classic UI to YAML — how to do it

**Explanation / approach**

* YAML gives versioned, code-based pipelines stored in repo, enabling review and reuse.
* Migration is manual for complex Classic pipelines — but you can export tasks/settings and convert to YAML templates.
* Plan the migration: pick an entry point pipeline, convert to modular templates, validate per environment.

**Practical migration steps**

1. Inventory classic pipelines — document triggers, variables, agent pools, artifacts, and approvals.
2. Export or copy the steps and recreate them in YAML. Use `azure-pipelines.yml` with stages mapped to release stages.
3. Create reusable templates for common steps (build, test, deploy).
4. Use service connections/variable groups in YAML via `variables` and `variableGroups`.
5. Implement approvals via Environments (environment-level approvals/approvals can be added in release gates or Environments in YAML).
6. Test in a feature branch; keep classic pipeline until parity is confirmed.

**Example: classic build → YAML build**
Classic build steps: checkout, npm install, build, publish artifact.
YAML equivalent:

```yaml
trigger:
  branches:
    include: [ main ]

pool:
  vmImage: 'ubuntu-latest'

steps:
- checkout: self
- task: NodeTool@0
  inputs:
    versionSpec: '18.x'
- script: |
    npm ci
    npm run build
  displayName: Build
- task: PublishBuildArtifacts@1
  inputs:
    pathToPublish: 'dist'
    artifactName: 'drop'
```

**Approvals**

* Replace classic release approvals with Environments and use environment approvals in project settings or YAML `environment:` with `resource` and `approvals` configured in the portal.

---

# 26. Builds are taking too long — how to improve pipeline efficiency

**Explanation / strategies**

* Cache dependencies, enable incremental builds, parallelize tasks, reduce image startup time, avoid unnecessary steps, use hosted vs self-hosted trade-offs, use artifact and container layer caching, and split heavy tests.

**Concrete optimizations**

1. **Cache dependencies**:

   * Maven: enable dependency cache (`~/.m2/repository`) or use Azure Pipelines Cache task.
   * Node: cache `~/.npm` or `node_modules` (prefer ci cache strategies).

```yaml
- task: Cache@2
  inputs:
    key: 'npm | "$(Agent.OS)" | package-lock.json'
    path: $(NPM_CACHE_FOLDER)
```

2. **Parallel jobs**: run independent service builds/tests in parallel.
3. **Incremental builds**: use Gradle incremental or Maven incremental build plugin; .NET: use `dotnet build` with incremental state; avoid `clean` when not needed.
4. **Test optimization**: split unit tests and integration tests; run slow tests less frequently; use test sharding.
5. **Use container images with preinstalled tools** to avoid installing SDKs every run.
6. **Avoid unnecessary artifacts uploads**: only publish what’s required.
7. **Use hosted caches / artifact feeds** for pipeline artifacts.
8. **Agent sizing**: use larger agents or dedicated self-hosted agents to reduce queue time.

**Example: caching npm and Docker build cache**

```yaml
- task: Cache@2
  inputs:
    key: 'npm | "$(Agent.OS)" | package-lock.json'
    path: $(Pipeline.Workspace)/.npm
- script: |
    npm ci
    npm run build
- task: Docker@2
  inputs:
    command: build
    Dockerfile: src/Dockerfile
    tags: |
      $(Build.BuildId)
    buildContext: .
    cacheFrom: |
      myregistry.azurecr.io/myimage:latest
```

---

# 27. Configure blue-green deployment using Azure pipelines

**Explanation**

* Blue-green deploys a new version (green) while current (blue) serves traffic. After validating green, you switch traffic to green.
* Implement via platform features: App Service deployment slots (swap), AKS with service selectors/ingress weight, or Azure Traffic Manager/Azure Front Door.

**Practical Azure Pipelines example (App Service swap)**

```yaml
stages:
- stage: Build
  jobs: ...
- stage: Deploy_Staging
  dependsOn: Build
  jobs:
  - deployment: DeployStaging
    environment: 'staging'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            inputs:
              appName: 'myapp'
              package: '$(Pipeline.Workspace)/drop/*.zip'
              deployToSlotOrASE: true
              resourceGroupName: 'rg'
              slotName: 'staging'

- stage: Swap
  dependsOn: Deploy_Staging
  jobs:
  - job: SwapSlots
    steps:
    - task: AzureCLI@2
      inputs:
        azureSubscription: 'ServiceConnection'
        scriptType: bash
        scriptLocation: inlineScript
        inlineScript: |
          az webapp deployment slot swap --resource-group rg --name myapp --slot staging --target-slot production
```

**Validation**

* After deploy to staging, run smoke tests against the staging slot. If OK, perform the slot swap. If not, do not swap (rollback = do nothing or redeploy).

**AKS approach**

* Use two deployments `myapp-blue` and `myapp-green` with the same service. Change ingress/traffic weights via Helm or Kubernetes Service mesh (Istio) or update BackendPool weights in Azure Application Gateway.

---

# 28. Integrate Terraform deployments with CI/CD

**Explanation**

* CI: validate and plan Terraform on pull requests. CD: apply approved plans to infra.
* Use remote state (Azure Storage backend), lock state (via blob leases or Terraform Cloud), and service principal for authentication.

**Practical pipeline flow**

1. `terraform fmt` and `terraform validate`
2. `terraform init` with backend configured
3. `terraform plan` -> upload plan artifact
4. Manual approval (or automated for non-prod)
5. `terraform apply` using saved plan

**Example Azure Pipelines YAML**

```yaml
variables:
  ARM_SUBSCRIPTION_ID: '$(serviceConnection.subscriptionId)'
  ARM_CLIENT_ID: '$(servicePrincipalId)'
  ARM_CLIENT_SECRET: '$(servicePrincipalSecret)'
  ARM_TENANT_ID: '$(tenantId)'

stages:
- stage: Terraform_Plan
  jobs:
  - job: Plan
    pool: { vmImage: 'ubuntu-latest' }
    steps:
    - task: AzureCLI@2
      inputs:
        scriptType: bash
        scriptLocation: inlineScript
        inlineScript: |
          cd infra
          terraform init -backend-config="storage_account_name=$(tfstateStorage)"
          terraform validate
          terraform plan -out=tfplan
          terraform show -no-color -json tfplan > tfplan.json
    - publish: infra/tfplan
      artifact: tfplan

- stage: Terraform_Apply
  dependsOn: Terraform_Plan
  condition: and(succeeded(), eq( variables['Build.Reason'], 'Manual' )) # require manual approval
  jobs:
  - job: Apply
    steps:
    - download: current
      artifact: tfplan
    - script: |
        cd infra
        terraform apply -input=false tfplan
```

**Security**

* Store credentials in Azure DevOps variable groups / Key Vault; restrict who can approve the apply stage.

---

# 29. A secret has been exposed in logs — how to secure pipelines going forward

**Immediate remediation**

1. **Revoke & rotate the secret immediately** (credentials, tokens, keys).
2. Identify exposures and purge/history: if secret was committed to repo, remove it with `git filter-repo` / BFG and force-push (and rotate secret).
3. Reissue new credentials and update all systems that used the old secret.

**Long-term prevention**

* Use pipeline secrets: variable groups marked secret or use Azure Key Vault integration instead of inline secrets.
* Use secret masking and ensure agents don’t print environment variables. Example: use Azure DevOps pipeline secrets (they are masked in logs).
* Avoid printing secrets: don't echo variables, avoid verbose debugging that dumps env.
* Use service connections and managed identities where possible — these eliminate static secrets.
* Limit scope & lifetime of secrets (least privilege).
* Add scanning: pre-commit hooks `git-secrets`, CI secret scanning (detective).
* Use structured logging and filter sensitive fields.

**Example: use Azure Key Vault in pipeline**

```yaml
variables:
- group: my-variable-group

steps:
- task: AzureKeyVault@2
  inputs:
    azureSubscription: 'ServiceConnection'
    KeyVaultName: 'myKeyVault'
    SecretsFilter: 'db-password,api-key'
    RunAsPreJob: true
# use $(db-password) and it's masked
```

**Masking in custom scripts**

* Do not `set -x` or if you must, un-set secrets: `set +x` around secret usage.
* Example in Bash:

```bash
set +x
export DB_PASS=$(az keyvault secret show --name db-pass --vault-name mykv --query value -o tsv)
set -x
# use $DB_PASS in commands (not echoed)
```

---

# 30. Deploy WAR/JAR files to Tomcat servers using Azure pipelines — how to automate it

**Explanation**

* You can deploy via Tomcat Manager (HTTP) or by copying files to the server and restarting Tomcat. Use secure channels (SSH, SFTP) or an automated deployment tool.

**Options**

1. **Tomcat Manager (HTTP)** — deploy `/manager/text` commands with credentials.
2. **SSH + scp** — copy WAR to Tomcat `webapps/` and restart.
3. **Use an agent on the target host** — run local deploy scripts.

**Practical examples**

**A) Using Tomcat Manager (curl)**

```yaml
- task: PublishBuildArtifacts@1
  inputs:
    pathToPublish: 'target/*.war'
    artifactName: 'war'
- job: Deploy
  pool:
    vmImage: 'ubuntu-latest'
  steps:
  - download: current
    artifact: war
  - script: |
      WAR_FILE=$(ls $(Pipeline.Workspace)/war/*.war | head -n1)
      TOMCAT_USER=$(TOMCAT_USER)
      TOMCAT_PASS=$(TOMCAT_PASS)
      TOMCAT_URL="https://tomcat.example.com:8443/manager/text"
      # Deploy (update)
      curl --fail -u $TOMCAT_USER:$TOMCAT_PASS -T "$WAR_FILE" "$TOMCAT_URL/deploy?path=/myapp&update=true"
    env:
      TOMCAT_USER: $(tomcatUser)   # secret pipeline variable
      TOMCAT_PASS: $(tomcatPass)
```

**B) SSH + SCP + restart (recommended for full control)**

```yaml
- task: CopyFiles@2
  inputs:
    SourceFolder: 'target'
    Contents: '*.war'
    TargetFolder: '$(Build.ArtifactStagingDirectory)'
- task: PublishBuildArtifacts@1
  inputs:
    pathToPublish: '$(Build.ArtifactStagingDirectory)'
    artifactName: 'war'
- job: DeployToTomcat
  pool: { vmImage: 'ubuntu-latest' }
  steps:
  - task: DownloadPipelineArtifact@2
    inputs:
      artifact: 'war'
  - task: SSH@0
    inputs:
      sshEndpoint: 'TomcatSSHServiceConnection'
      runOptions: 'inline'
      inline: |
        set -e
        scp $(Pipeline.Workspace)/war/*.war tomcat@tomcat-server:/opt/tomcat/webapps/
        # Optionally remove old exploded dir to force redeploy
        ssh tomcat@tomcat-server 'rm -rf /opt/tomcat/webapps/myapp; systemctl restart tomcat'
```

> Use an Azure DevOps service connection for SSH (public key), and store credentials as secrets.

**C) If deploying many Tomcat servers**

* Use Ansible playbook executed from pipeline to copy and restart across hosts (idempotent and parallel).

---

---

# 31. Enable zero-downtime deployment for a .NET app

**Approach:** Use platform features that switch traffic after new version is healthy (App Service deployment slots, Kubernetes rolling updates, or load-balancer swap). Deploy to a staging slot (or new replica set), run smoke tests, then swap/shift traffic. Keep DB migrations backward compatible (expand-then-contract) and use connection draining/session affinity techniques if needed.
**Example (Azure App Service slots + pipeline stage):**

```yaml
- stage: Deploy_Staging
  jobs:
  - deployment: DeployStaging
    environment: 'staging'
    strategy: runOnce:
      deploy:
        steps:
        - task: AzureWebApp@1
          inputs:
            appName: 'my-dotnet-app'
            package: '$(Pipeline.Workspace)/drop/*.zip'
            deployToSlotOrASE: true
            slotName: 'staging'
        - script: curl -f https://myapp-staging.azurewebsites.net/health || exit 1
- stage: Swap
  dependsOn: Deploy_Staging
  jobs:
  - script: az webapp deployment slot swap --resource-group rg --name my-dotnet-app --slot staging --target-slot production
```

---

# 32. NodeJS build fails in `npm install` — steps to fix

**Approach:** Capture diagnostic logs, check Node/npm versions, network/registry issues, lockfile problems, corrupted cache, or native module build failures. Reproduce locally with same Node version, clear caches, and verify registry/auth.
**Checklist & commands:**

```bash
# reproduce with verbose logs
NODE_ENV=production npm ci --loglevel verbose

# clear cache
npm cache clean --force

# ensure Node version
nvm use 18
# if private registry/auth
npm config set registry https://registry.mycompany.com
# pipeline: install Node version and cache .npm
```

**Azure pipeline snippet:**

```yaml
- task: NodeTool@0; inputs: {versionSpec: '18.x'}
- task: Cache@2; inputs: {key: 'npm | "$(Agent.OS)" | package-lock.json', path: $(Pipeline.Workspace)/.npm}
- script: npm ci --prefer-offline --no-audit --loglevel warn
```

---

# 33. Pipeline for multi-environment (Dev/QA/Prod)

**Approach:** Create a canonical pipeline with stages for each environment; include environment-specific variables, approvals, and gates. Use artifact promotion (same artifact moves through stages) and environment resources for RBAC/approvals. Parameterize configs via variable groups or Key Vault.
**Example:**

```yaml
stages:
- stage: Dev
  jobs: [...]
- stage: QA
  dependsOn: Dev
  condition: succeeded()
  variables:
    - group: 'qa-variables'
  jobs: [...]
- stage: Prod
  dependsOn: QA
  condition: and(succeeded(), eq(variables['Release.Approved'],'true'))
  environment: 'production'
  jobs: [...]
```

---

# 34. Handle pipeline dependencies between microservices

**Approach:** Treat microservices as independent pipelines; use artifact feeds and triggered pipelines for dependency changes. Use versioned artifacts, semantic versioning, or commit range detection to decide dependent builds. Or use a change-graph/orchestration pipeline to sequence builds.
**Example (Azure DevOps Trigger on artifact):**

```yaml
# service-b pipeline triggers when service-a publishes artifact
resources:
  pipelines:
    - pipeline: serviceA
      source: service-a
      trigger: true
steps:
- download: serviceA
- script: echo "Use service A artifact version $(resources.pipeline.serviceA.runId)"
```

---

# 35. Integrate Git branching strategy with pipelines

**Approach:** Map branches to pipeline behavior: feature branches run lint/tests, develop run integration tests, main/release trigger full CI + artifacts and gated CD. Use path and branch filters, PR validation builds, and status checks.
**Example (branch filters & PR validation):**

```yaml
trigger:
  branches:
    include: [ main, develop ]
pr:
  branches:
    include: [ develop, main ]
paths:
  include:
    - 'src/*'
```

---

# 36. Configure CI/CD for an app on Azure App Service

**Approach:** Build artifact in CI, run tests, publish artifact (zip), then use Azure Web App deploy task to push to App Service slots. Use slot swap for zero-downtime and Key Vault for secrets.
**Example pipeline steps:**

```yaml
- task: DotNetCoreCLI@2; inputs: {command: 'publish', projects: '**/*.csproj', arguments: '-c Release -o $(Build.ArtifactStagingDirectory)'}
- task: PublishBuildArtifacts@1
- task: AzureWebApp@1; inputs: {appName: 'myapp', package: '$(Build.ArtifactStagingDirectory)/**.zip'}
```

---

# 37. Troubleshoot when Azure agent hangs during builds

**Approach:** Collect diagnostic logs, enable `system.debug=true`, check agent logs, check resource limits (disk, memory), network connectivity, and long-running steps. If hosted agent hangs, try a different VM image or rerun; for self-hosted, inspect agent service, update agent, restart, and check antivirus/firewall.
**Diagnostics:**

```yaml
variables:
  system.debug: true
# Also run:
- script: df -h && free -m && ps aux --sort=-%mem | head
```

---

# 38. Container image builds for Java apps using Azure pipelines

**Approach:** Build JAR, produce a small JVM image (use distroless/temurin), use Docker build or BuildKit, push to ACR with cache and tags. Optionally use multi-stage Dockerfile to reduce size.
**Dockerfile (multi-stage) & pipeline:**

```dockerfile
# build stage
FROM maven:3.9-eclipse-temurin-17 as build
WORKDIR /app
COPY pom.xml ./
COPY src ./src
RUN mvn -B -DskipTests package

# runtime stage
FROM eclipse-temurin:17-jre-jammy
COPY --from=build /app/target/myapp.jar /app/myapp.jar
ENTRYPOINT ["java","-jar","/app/myapp.jar"]
```

```yaml
- task: Docker@2
  inputs:
    command: buildAndPush
    repository: myregistry.azurecr.io/myapp
    dockerfile: Dockerfile
    tags: $(Build.BuildId)
```

---

# 39. Handle secrets rotation in pipelines without downtime

**Approach:** Use short-lived credentials, Key Vault/Secrets Manager, and support secret versioning. Deploy new credential alongside old (dual-key strategy), update consumers to read secret by name (latest version), and rotate: add new secret, switch usage atomically, then remove old after verification. Use managed identities to avoid secrets when possible.
**Example (Azure Key Vault + staged rollout):**

1. Add `secret-v2` while `secret-v1` in use.
2. Update app config to read `secret` from Key Vault (point secret name to a Key Vault secret which you update to value v2).
3. Redeploy, verify, then delete v1.

---

# 40. Configure a gated check-in policy with pipelines

**Approach:** Use branch policies + required build validation on the branch (e.g., `main`/`develop`) so PRs must pass CI before merge. Add required approvers, work item linking, and status checks.
**Azure DevOps steps:** In Project Settings → Repos → Branches → Add branch policy → Require pull request → Add build validation pointing to YAML pipeline (build must succeed to complete PR).

---

# 41. Ensure compliance & governance in CI/CD pipelines

**Approach:** Enforce IaC scanning, SCA, secret scanning, policy-as-code (e.g., Azure Policy), RBAC, audit logging, artifact signing, and immutable artifact repositories. Add gating checks and automated audits as pipeline stages. Use environment approvals and least-privilege service principals.
**Example gate stage (policy checks):**

```yaml
- stage: SecurityChecks
  jobs:
  - script: ./scripts/run-sast.sh && ./scripts/run-sca.sh
    continueOnError: false
```

---

# 42. Configure automated tests in the pipeline

**Approach:** Separate test types: unit (fast) on PRs, integration (slower) on merge to develop, E2E on nightly/canary. Use test reports (JUnit/Trx) for pass/fail metrics and publish results. Parallelize and shard large suites.
**Example (.NET & publish test results):**

```yaml
- task: DotNetCoreCLI@2; inputs: {command: 'test', projects: '**/*Tests/*.csproj', arguments: '--logger trx;LogFileName=testresults.trx'}
- task: PublishTestResults@2; inputs: {testResultsFiles: '**/*.trx', mergeTestResults: true}
```

---

# 43. Deploy .NET app with DB schema migrations

**Approach:** Separate schema migrations from application deploy (run migrations as an orchestrated step). Use migration tools (EF Core Migrations, Flyway, Liquibase). Prefer offline-safe migrations (additive first). Use rolling/blue-green deployment patterns and backward-compatible migrations (add columns, then backfill, then switch code to use new column).
**Example (EF Core CLI step in pipeline):**

```yaml
- script: dotnet ef database update --project src/MyApp.Infrastructure --startup-project src/MyApp.Api
  env:
    ConnectionStrings__Default: $(prodConnectionString)
```

Or create a migration job that runs before traffic switch during release.

---

# 44. Build pipelines that work across multiple repos

**Approach:** Use templates stored in a central repo, or use pipeline resources to consume artifacts from other repos. Use a mono-orchestration pipeline that triggers per-repo pipelines and aggregates artifacts. Centralize common steps as library/template for consistency.
**Example (Azure DevOps pipeline resource):**

```yaml
resources:
  repositories:
  - repository: common-templates
    type: git
    name: infra/common-templates
steps:
- template: templates/build.yml@common-templates
```

---

# 45. Integrate Azure Monitor with pipelines

**Approach:** Emit pipeline metrics/logs to Azure Monitor or Application Insights using webhooks, Azure Monitor REST APIs, or custom telemetry in deployment scripts. Monitor deployments, failures, durations and add alerts on failed releases or long-running jobs. Also enable App Insights for the app and surface telemetry in deployment dashboards.
**Example (send deployment telemetry via az monitor metrics or Application Insights):**

```bash
az monitor metrics create -n "deploymentFailures" --resource /subscriptions/... --value 1
# or post custom event to App Insights
```

Or call an Azure Function or REST API that writes custom telemetry after deploy.

---

# 46. NodeJS build failing due to dependency vulnerabilities — approach

**Approach:** Run `npm audit` and SCA tools in CI. For vulnerabilities: prioritize fixes, update packages (patch/major according to semver policy), apply patches or replace libs, or add temporary mitigations. Use automated PRs (Dependabot/renovate) and block high/severe vulnerabilities via policy or required remediation SLA.
**Pipeline snippet to fail on high severity:**

```yaml
- script: |
    npm audit --json > audit.json
    node scripts/check-audit.js audit.json  # custom script to fail on severity threshold
```

---

# 47. Implement deployment rings (Dev → Canary → Production)

**Approach:** Deploy progressively: Dev (internal), Canary (small % of users), Production (all). Use traffic splitting (App Gateway/Front Door/Ingress controller weights) or feature flags to route a percentage to new deployment. Automate health checks and promotion.
**Example (Kubernetes with ingress weight via service mesh or App Gateway):**

1. Deploy `v2` alongside `v1`.
2. Adjust ingress weights to 10% to v2.
3. Monitor metrics and expand to 100% on success.
   (Automation: pipeline runs `kubectl apply` then updates weights via `kubectl patch` or controller API.)

---

# 48. Configure approvals for production deployment

**Approach:** Use environment-level approvals and checks in the CI/CD system (Azure DevOps Environments with approvals, GitHub environments). Require specific approvers, add required work items or release notes, and enforce manual intervention gates in YAML.
**Example (Azure DevOps YAML environment approval configured in portal):**

```yaml
- stage: Prod
  environment: 'production' # approvals set in project settings for this environment
  jobs: [...]
```

Set approvers in Project Settings → Environments → production → Approvals and checks.

---

# 49. Set up CI/CD for containerized apps on AKS

**Approach:** Build images, push to registry (ACR), run image scanning, then deploy to AKS via Helm/Kustomize/GitOps. Use image tags by build id, and promote same image across environments. Optionally use Flux/ArgoCD for GitOps deploys. Include health checks and rollbacks.
**Example pipeline flow:**

```yaml
- task: Docker@2 buildAndPush -> push to ACR
- task: HelmDeploy@0 -> upgrade --install myapp ./chart --set image.tag=$(Build.BuildId)
```

---

# 50. Enforce pipeline quality gates

**Approach:** Define gates like lint, unit-test pass, SCA/SAST thresholds, code coverage minimums, and IaC policy checks. Fail the pipeline if any gate fails. Use branch policies to prevent merges until gates pass. Automate policy checks and require human approvals for exceptions.
**Example (YAML stage gates):**

```yaml
- stage: QualityGates
  jobs:
  - script: ./scripts/run-lint.sh
  - script: ./scripts/run-sast.sh
  - script: ./scripts/check-coverage.sh --min 80
    continueOnError: false
```

---

# 51. What is Ansible, and why is it used in automation?

**Explanation**
Ansible is an open-source automation tool that automates configuration management, application deployment, orchestration, and provisioning. It uses an agentless architecture (SSH for Linux, WinRM for Windows) and simple YAML files to describe automation tasks. Ansible is popular because it’s easy to learn, idempotent (re-running tasks yields same state), declarative, integrates with many clouds/tools, and scales from single servers to large fleets.

**When to use it**

* Provisioning VMs, network devices, cloud resources
* Configuring OS and middleware (packages, services, users)
* Deploying applications and running multi-step release processes
* Orchestrating workflows across many hosts

**Practical one-liner**

```bash
# Install on controller (Ubuntu)
sudo apt-get update && sudo apt-get install -y ansible
```

---

# 52. What are Playbooks in Ansible?

**Explanation**
A **Playbook** is the primary unit of automation in Ansible — a YAML file that contains one or more *plays*. Each play targets one or more hosts and runs a sequence of *tasks* (Ansible module calls) to move those hosts from their current state toward a desired state. Playbooks can include variables, conditionals, loops, handlers, and roles.

**Key features**

* Declarative tasks (what state you want)
* Reusable & modular (includes, roles, templates)
* Can orchestrate multi-host operations in stages

**Minimal example: `site.yml`**

```yaml
- name: Configure web servers
  hosts: webservers
  become: yes

  vars:
    http_port: 8080

  tasks:
    - name: Ensure Nginx is installed
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Deploy Nginx config template
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: '0644'
      notify: Restart nginx

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

Run it:

```bash
ansible-playbook -i inventory site.yml
```

---

# 53. What is an Inventory file?

**Explanation**
The **inventory** defines the hosts (machines) Ansible manages and groups them logically. Inventory can be a simple INI/ YAML file or dynamically provided by a script/plug-in. Inventories also assign variables to hosts/groups.

**Static INI example `inventory`**

```
[webservers]
web1.example.com ansible_user=ubuntu
web2.example.com ansible_user=ubuntu

[dbservers]
db1.example.com ansible_user=ubuntu

[all:vars]
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

**YAML inventory example `inventory.yml`**

```yaml
all:
  children:
    webservers:
      hosts:
        web1.example.com:
          ansible_user: ubuntu
        web2.example.com:
          ansible_user: ubuntu
    dbservers:
      hosts:
        db1.example.com:
          ansible_user: ubuntu
```

Use with:

```bash
ansible -i inventory webservers -m ping
```

---

# 54. Difference between static and dynamic inventory

**Static inventory**

* A plain file (INI or YAML) listing hosts/groups and static variables.
* Good for small, fixed infrastructure.
* Easy to version in Git.

**Dynamic inventory**

* A script or plugin that queries an external system (cloud provider, CMDB, database) and outputs hosts/groups in JSON/YAML at runtime.
* Required when infrastructure is dynamic (auto-scaling, ephemeral hosts).
* Examples: AWS EC2 plugin, Azure, GCP, VMware, custom scripts.

**Example: using AWS EC2 dynamic inventory**

```bash
# Enable built-in AWS EC2 inventory plugin in ansible.cfg or pass -i
ansible-inventory -i aws_ec2.yml --list
```

`aws_ec2.yml` is an inventory plugin config that queries EC2 and returns hosts and metadata.

---

# 55. Explain Ansible ad-hoc commands

**Explanation**
Ad-hoc commands are quick, one-off commands issued from the CLI to run a single module on one or many hosts — useful for immediate tasks (ping, package install, restart services) without writing a playbook.

**Examples**

* Ping hosts:

```bash
ansible -i inventory webservers -m ping
```

* Install package:

```bash
ansible -i inventory webservers -m apt -a "name=tree state=present" --become
```

* Copy a file:

```bash
ansible -i inventory webservers -m copy -a "src=local.conf dest=/tmp/local.conf mode=0644"
```

Ad-hoc is great for troubleshooting, quick fixes, and exploratory work. For repeatable logic use playbooks.

---

# 56. What are Ansible roles?

**Explanation**
**Roles** are a standardized way to package reusable automation. Each role encapsulates tasks, handlers, defaults, vars, files, templates, and optionally tests. Roles promote reuse, readability, and sharing (within org or community).

**Typical role structure**

```
roles/
  myapp/
    tasks/
      main.yml
    handlers/
      main.yml
    templates/
      config.j2
    files/
    vars/
      main.yml
    defaults/
      main.yml
    meta/
      main.yml
```

**Example: use a role in a playbook**

```yaml
- hosts: webservers
  roles:
    - role: myorg.nginx
      vars:
        nginx_port: 8080
```

You can create role skeleton quickly:

```bash
ansible-galaxy init myorg.nginx
```

---

# 57. What is Ansible Galaxy?

**Explanation**
Ansible Galaxy is the community hub and repository for sharing Ansible content (roles, collections). It provides a place to discover, download, rate and publish reusable roles and collections. `ansible-galaxy` CLI also handles installation of roles/collections from Galaxy or Git.

**Usage examples**

* Install a role from Galaxy:

```bash
ansible-galaxy install geerlingguy.nginx
```

* Install a collection:

```bash
ansible-galaxy collection install community.mysql
```

* Add `requirements.yml` for CI:

```yaml
# requirements.yml
roles:
  - name: geerlingguy.nginx
collections:
  - name: community.mysql
```

Install in pipeline:

```bash
ansible-galaxy install -r requirements.yml
ansible-galaxy collection install -r requirements.yml
```

---

# 58. What is `ansible.cfg` used for?

**Explanation**
`ansible.cfg` is the configuration file controlling Ansible behavior — defaults for inventory path, remote user, SSH args, callback plugins, roles path, forks (parallelism), retry files, and more. It can live in `/etc/ansible/ansible.cfg`, `~/.ansible.cfg`, or the project directory (project-level overrides are common).

**Sample `ansible.cfg` (project-level)**

```ini
[defaults]
inventory = ./inventory
remote_user = ubuntu
roles_path = ./roles
forks = 20
retry_files_enabled = False
host_key_checking = False

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
```

**Notes**

* Use project `ansible.cfg` to set team defaults without changing global env.
* Keep secrets out of `ansible.cfg` — use vault or external secrets.

---

# 59. What are Handlers in Ansible?

**Explanation**
**Handlers** are special tasks that run only when notified by other tasks. They’re used for operations that should happen once after changes — e.g., restart a service only when configuration changed. Handlers are idempotent and run at the end of a play (after all tasks in the host).

**Example: notify a handler**

```yaml
tasks:
  - name: Deploy app config
    template:
      src: app.conf.j2
      dest: /etc/myapp/app.conf
    notify: Restart myapp

handlers:
  - name: Restart myapp
    service:
      name: myapp
      state: restarted
```

If the template task reports `changed: true`, the handler runs once for that host.

---

# 60. What are Ansible Facts?

**Explanation**
**Facts** are system information automatically gathered by Ansible via the `setup` module (OS, IPs, CPU, memory, file system, interfaces, kernel, distribution). They are available as variables (e.g., `ansible_facts['ansible_default_ipv4']['address']` or shorthand `ansible_default_ipv4.address`) and are used for conditional tasks, templating, or dynamic decisions.

**How to view facts**

```bash
ansible -i inventory web1 -m setup
# or limit keys
ansible -i inventory web1 -m setup -a 'filter=ansible_os_family'
```

**Example usage in a playbook**

```yaml
- hosts: all
  tasks:
    - name: Show OS family
      debug:
        msg: "This host runs {{ ansible_facts['os_family'] | default(ansible_facts['ansible_os_family']) }}"
    - name: Install package differently on Debian vs RedHat
      apt:
        name: httpd
        state: present
      when: ansible_facts['os_family'] == 'Debian'
```

---


