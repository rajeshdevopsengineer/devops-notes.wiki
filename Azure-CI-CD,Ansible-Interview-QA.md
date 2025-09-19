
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


