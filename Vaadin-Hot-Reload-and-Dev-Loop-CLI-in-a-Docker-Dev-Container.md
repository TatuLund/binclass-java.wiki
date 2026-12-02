# Vaadin Hot Reload and Dev Loop CLI in a Docker Dev Container

Vaadin's Dev Loop CLI provides an edit-to-running-application workflow designed for both developers and AI coding agents. It compiles changed sources, applies changes through hot swapping when possible, restarts when necessary, handles frontend changes, and reports whether the change actually became live.

Running this workflow inside a sandboxed Linux development container adds another useful isolation boundary. The coding agent can build, run, test, and modify the application inside the container, but for security it is not permitted to create Git commits. The source tree is shared between the host and the sandbox so the developer can review and commit the agent's changes from the host.

There is, however, an important detail when Docker Desktop is running on Windows: source code can be shared between Windows and the Linux container, but the compiled `.class` files used for hot swapping need to be on a native Linux filesystem. This article describes such a setup, using binclass-java as a concrete multi-module example.

## Why use the Dev Loop CLI?

The Vaadin Dev Loop CLI, `.vaadin/vaadin-dev`, owns the application's development cycle. Instead of an agent manually rebuilding and restarting the application after an edit, the workflow becomes:

```
.vaadin/vaadin-dev status
.vaadin/vaadin-dev start

# edit files

.vaadin/vaadin-dev apply
```


The apply command determines the changed sources, compiles them and makes the resulting changes live. It reports a terminal result through its exit code: 0 when the change is live or there was nothing to do, 1 on failure, and 4 when a newer apply superseded the current one.

This is particularly useful for an AI agent. The agent gets an explicit result from the development runtime instead of having to infer from a build command or screenshot whether its Java change actually reached the running application.

The Dev Loop CLI is currently documented by Vaadin as a *preview feature*.

## Prerequisites

The Dev Loop CLI currently requires:

- Java 21 or newer.
- Maven, either through the Maven wrapper or mvn on PATH.
- The optional com.vaadin:vaadin-dev Maven dependency.
- Network access during installation when HotswapAgent is provisioned.

A JetBrains Runtime is strongly recommended. Vaadin's documentation explains that enhanced class redefinition is provided by JBR; with a stock JDK, structural changes cannot be hot swapped and the Dev Loop CLI instead needs to escalate such changes to a restart.

The traditional Vaadin HotswapAgent documentation describes the equivalent manual configuration: install JBR, install HotswapAgent under the JBR runtime, and start the JVM with:

```
-XX:+AllowEnhancedClassRedefinition
-XX:HotswapAgent=fatjar
```

## The container architecture

A useful arrangement on Windows with Docker Desktop is:

```
Windows host
    repository
       |
       | shared workspace
       v
Linux dev container
    source files
    pom.xml
    .vaadin/
    .agents/
       |
       +-- JBR
       +-- Maven
       +-- Node
       +-- Vaadin Dev Loop
       |
       +-- Docker volume: ~/.m2
       +-- Docker volume: module-a/target
       +-- Docker volume: module-b/target
       +-- ...
```

The repository remains shared with Windows. Generated Maven target directories are mounted separately as Docker named volumes.

Mount the `target` directories used for hot swapping on a native Linux filesystem, such as Docker named volumes. HotswapAgent running on JBR needs to receive Linux filesystem notifications (`inotify`) when recompilation updates a `.class` file. On a Windows bind mount, the updated file can be visible inside the container without a corresponding notification. Keeping `target` on a Linux volume lets HotswapAgent detect the change while the source files remain shared with Windows.

## Case study: binclass-java

binclass-java is a multi-module Maven project containing the following modules:

```
binclass-algorithms
binclass-cli
binclass-components
binclass-ui
```

and a root Maven project.

The application module is binclass-ui, but this does not mean that only its build output matters.

Vaadin's Dev Loop CLI understands Maven reactors. The documentation states that the application's dependent reactor modules participate in the development loop as well. An edit to a sibling library can therefore reach the running application without manually rebuilding the entire reactor. The status command reports which modules are participating.

For a containerized multi-module project, generated output for the participating modules therefore needs to be writable and accessible within the development environment.

## Dev Container configuration

The project uses `.devcontainer/devcontainer.json` to define the development environment.

The essential pattern is:

```
{
  "name": "Vaadin Java Dev Container",

  "build": {
    "dockerfile": "Dockerfile",
    "context": ".."
  },

  "features": {
    "ghcr.io/devcontainers/features/node:1": {
      "version": "24"
    }
  },

  "mounts": [
    "source=project-module-a-target,target=/workspaces/project/module-a/target,type=volume",
    "source=project-module-b-target,target=/workspaces/project/module-b/target,type=volume",
    "source=project-maven-cache,target=/home/vscode/.m2,type=volume"
  ],

  "postCreateCommand": "bash .devcontainer/post-create.sh",

  "remoteUser": "vscode"
}
```

In binclass-java, the corresponding target mounts can be defined for the Maven modules participating in the build.

For example:

```
"mounts": [
  "source=binclass-algorithms-target,target=/workspaces/binclass_java/binclass-algorithms/target,type=volume",
  "source=binclass-cli-target,target=/workspaces/binclass_java/binclass-cli/target,type=volume",
  "source=binclass-components-target,target=/workspaces/binclass_java/binclass-components/target,type=volume",
  "source=binclass-ui-target,target=/workspaces/binclass_java/binclass-ui/target,type=volume",
  "source=binclass-maven-cache,target=/home/vscode/.m2,type=volume"
]
```


The volume names on the left are arbitrary Docker volume names. The target values on the right are paths inside the development container.

## Why explicit module mounts?

It would be convenient to tell `devcontainer.json` to find every Maven module and automatically mount every target directory as a volume.

Unfortunately, mounts are part of container creation. A script running inside the container can discover Maven modules, but at that point Docker has already established the container's mounts.

For a single-module application, the configuration can consequently be very generic:

```
"mounts": [
  "source=vaadin-target,target=${containerWorkspaceFolder}/target,type=volume",
  "source=maven-cache,target=/home/vscode/.m2,type=volume"
]
```


For a multi-module Maven reactor, explicitly add a volume for each module whose output needs to participate in the development loop.

## Configure Maven clean for mounted target directories

By default, `mvn clean` tries to remove the `target` directory itself. If that directory is a mount point, Maven can delete its contents but fails when it tries to remove the mount point. Add the following plugin under `<build><plugins>` in the project's POM (or in the parent POM inherited by the modules):

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-clean-plugin</artifactId>
    <version>3.5.0</version>
    <configuration>
        <excludeDefaultDirectories>true</excludeDefaultDirectories>
        <filesets>
            <fileset>
                <directory>${project.build.directory}</directory>
                <includes>
                    <include>**/*</include>
                </includes>
                <followSymlinks>false</followSymlinks>
            </fileset>
        </filesets>
    </configuration>
</plugin>
```

This disables Maven's default directory deletion and cleans the contents of `${project.build.directory}` without removing the mount point. If you have configured build outputs outside that directory, add separate filesets for them. See the [binclass-java parent POM](https://github.com/TatuLund/binclass-java/blob/master/pom.xml#L84).

## Reproducibly installing JBR, Maven and HotswapAgent

A disposable development container should not depend on manually installing JBR every time it is rebuilt.

Use a `.devcontainer/Dockerfile` to turn those runtime requirements into part of the environment definition.

For example, using SDKMAN:

```
FROM mcr.microsoft.com/devcontainers/java:25-bookworm

ARG JBR_VERSION
ARG MAVEN_VERSION
ARG HOTSWAP_AGENT_VERSION

ENV SDKMAN_DIR=/home/vscode/.sdkman

USER root

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       ca-certificates \
       curl \
       zip \
       unzip \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p "${SDKMAN_DIR}" \
    && chown -R vscode:vscode "${SDKMAN_DIR}"

USER vscode

RUN if [ ! -s "${SDKMAN_DIR}/bin/sdkman-init.sh" ]; then \
      curl -fsSL "https://get.sdkman.io" | bash; \
    fi

RUN test -n "${JBR_VERSION}" \
    && test -n "${MAVEN_VERSION}" \
    && sed -i 's/^sdkman_auto_answer=.*/sdkman_auto_answer=true/' \
       "${SDKMAN_DIR}/etc/config" \
    && sed -i 's/^sdkman_auto_selfupdate=.*/sdkman_auto_selfupdate=false/' \
       "${SDKMAN_DIR}/etc/config" \
    && bash -lc '\
      source "${SDKMAN_DIR}/bin/sdkman-init.sh" && \
      sdk install java "${JBR_VERSION}" && \
      sdk default java "${JBR_VERSION}" && \
      sdk install maven "${MAVEN_VERSION}" && \
      sdk default maven "${MAVEN_VERSION}" \
    '

ENV JAVA_HOME=/home/vscode/.sdkman/candidates/java/current
ENV MAVEN_HOME=/home/vscode/.sdkman/candidates/maven/current
ENV PATH="${JAVA_HOME}/bin:${MAVEN_HOME}/bin:${PATH}"
```


Pin the actual JBR and Maven versions in the Dev Container configuration instead of asking SDKMAN for whatever happens to be latest. This makes rebuilding the environment much more predictable.

Vaadin's manual HotswapAgent documentation places the agent at:

```
$JAVA_HOME/lib/hotswap/hotswap-agent.jar
```


and requires that exact `hotswap-agent.jar` filename when configuring JBR manually.

However, when using the Vaadin Dev Loop CLI itself, note that its installation process already provisions the HotswapAgent it uses beneath:

```
~/.vaadin/devloop
```

Vaadin specifically designed this provisioning step so the asset can be fetched while network access is available and then used later in a container or sandboxed agent environment.

Choose the provisioning mechanism appropriate to how you launch the application rather than maintaining two independent copies unnecessarily.

## Commercial components and TestBench

If the project uses commercial Vaadin components or TestBench, set `VAADIN_PRO_KEY` in the host environment before opening the dev container. Add this property to `.devcontainer/devcontainer.json` to forward the key to the dev container's terminals and tasks:

```json
{
  "remoteEnv": {
    "VAADIN_PRO_KEY": "${localEnv:VAADIN_PRO_KEY}"
  }
}
```

Commit only the environment-variable reference, not the key itself. See the [TwinColSelect dev container configuration](https://github.com/TatuLund/TwinColSelect/blob/v25/.devcontainer/devcontainer.json#L29).

If TestBench runs its browser locally in the container, it needs both Chromium and ChromeDriver. A coding agent may be able to install them after a test fails, but preinstalling them lets tests run on the first attempt. In the Debian-based Dockerfile above, add `chromium` and `chromium-driver` to the existing `apt-get install` package list. See the [TwinColSelect Dockerfile](https://github.com/TatuLund/TwinColSelect/blob/v25/.devcontainer/Dockerfile#L14).

## Initialize mounted volumes

Docker named volumes may initially have ownership that does not allow the vscode user to write into them.

A generic `.devcontainer/post-create.sh` can prepare the Maven cache and all Maven module output directories:

```
#!/bin/bash
set -euo pipefail

WORKSPACE="${CONTAINER_WORKSPACE_FOLDER:-$(pwd)}"
USER_ID="$(id -u)"
GROUP_ID="$(id -g)"

echo "Initializing Maven development environment in $WORKSPACE"

sudo mkdir -p "$HOME/.m2/repository"
sudo chown -R "$USER_ID:$GROUP_ID" "$HOME/.m2"

find "$WORKSPACE" \
    -name pom.xml \
    -not -path '*/target/*' \
    -print0 |
while IFS= read -r -d '' pom; do
    module="$(dirname "$pom")"
    target="$module/target"

    echo "Initializing $target"

    sudo mkdir -p "$target"
    sudo chown -R "$USER_ID:$GROUP_ID" "$target"
done

echo
echo "Java:"
java -version

echo
echo "Maven:"
mvn -version

echo
echo "Node:"
node --version

echo
echo "npm:"
npm --version

echo
echo "Environment ready."
```


The discovery here is intentionally based on `pom.xml`, rather than existing target directories. A newly cloned project may not have any target directories yet.

The script therefore stays reusable even though the actual Docker volume declarations have to identify the modules explicitly.

## Install the Vaadin Dev Loop CLI

The application needs the optional Vaadin development dependency:

```
<dependency>
    <groupId>com.vaadin</groupId>
    <artifactId>vaadin-dev</artifactId>
    <optional>true</optional>
</dependency>
```


The Dev Loop CLI currently supports Maven projects; Vaadin's documentation says there is no Gradle equivalent yet.

Install it from the application module, not from the multi-module reactor root:

```
mvn vaadin:install-dev-cli
```


For example, when binclass-ui is the application module:

```
cd binclass-ui
mvn vaadin:install-dev-cli
```


Vaadin's documentation specifically requires running the install goal on the application module in a multi-module reactor.

The installation writes the CLI under:

```
.vaadin/
```


and AI-agent instructions under:

```
.agents/skills/vaadin-devloop/
.claude/skills/vaadin-devloop/
```


Vaadin recommends committing these generated files as project tooling so that developers and agents receive the same instructions.

## Running the development loop

Once installed, let the CLI own the application process.

Check state:

```
.vaadin/vaadin-dev status
```


Start the application if necessary:

```
.vaadin/vaadin-dev start
```


Then make a batch of changes and apply them:

```
.vaadin/vaadin-dev apply
```


If needed:

```
.vaadin/vaadin-dev restart
```


or stop the entire daemon:

```
.vaadin/vaadin-dev shutdown
```


Vaadin explicitly advises against simultaneously starting the application through Maven or an IDE run configuration while the Dev Loop daemon owns it, because the second launcher competes for the application port.

For visual changes, keep the application open in a browser before the first apply. Vaadin notes that stylesheet and theme pushes need a connected page to receive them.

## Troubleshooting HotswapAgent in a container

A particularly confusing failure mode looks like this:

1. JBR is running.
2. HotswapAgent initializes correctly.
3. The correct target/classes directory is being watched.
4. Saving a Java source recompiles the corresponding .class file.
5. The class file changes on disk.
6. HotswapAgent reports no file-change event.

First establish that compilation really happens:

```
stat target/classes/com/example/MyView.class
```


or:

```
sha256sum target/classes/com/example/MyView.class
```


Make an edit and check again.

If the class changes but the watcher remains silent, inspect filesystem events from inside the Linux container:

```
inotifywait -mr \
  -e create,modify,close_write,moved_to,delete \
  target/classes
```


If the class file changes but `inotifywait` reports no event on the Windows-shared filesystem, move that module's `target` directory to a Docker named volume and repeat the check.

This is particularly attractive for sandboxed AI development: the agent can edit and execute inside the container, while the source tree remains available to host-side tooling.

## Do not confuse compilation with hot swapping

A successful compilation only proves:

```
.java -> .class
```


The complete development path is:

```
source edit
    ↓
compile
    ↓
updated target/classes
    ↓
HotswapAgent / Dev Loop
    ↓
running JVM
    ↓
Vaadin refresh
    ↓
browser
```


If the changed class never reaches the runtime, investigate the boundary between compiler output and HotswapAgent rather than repeatedly changing compiler settings.

Vaadin's dedicated HotswapAgent documentation also makes the distinction clear: source changes need to be compiled for class reloading to occur.

## When hot swap is not enough

Not every application change can sensibly be represented by replacing an already-loaded class.

The Dev Loop CLI accounts for this. Vaadin documents cases where apply can escalate to a restart rather than incorrectly reporting that a class redefinition made the complete change live, including changes involving entity mappings, some Spring bean shape changes, new stereotyped classes, and frontend import changes.

The older manual HotswapAgent workflow likewise documents changes that require restarting the server, including startup-related configuration such as application shell annotations.

This is one reason the Dev Loop CLI is a better interface for an AI coding agent than direct HotswapAgent integration. The useful abstraction is not simply:

> "Did the JVM redefine my class?"

but:

> "Is my last change live?"

That is the contract the Dev Loop CLI is designed to provide.

## Hardening Copilot Agent Sessions

A development container protects the host from many effects of development tools, but an autonomous coding agent can still execute commands, access credentials, and connect to external services from inside the container. Visual Studio Code’s Copilot terminal sandbox adds a second, agent-specific boundary.

The sandbox applies restrictions to terminal commands executed by Copilot and to their child processes. It can also sandbox MCP and language servers managed for the session. It does not automatically sandbox unrelated processes started independently inside the container.

Add the following settings to `.vscode/settings.json`:

```
{
  "chat.agent.sandbox.enabled": true,
  "chat.agent.sandbox.allowUnsandboxedCommands": false,

  "chat.agent.sandbox.network.allowNetwork": true,
  "chat.agent.sandbox.network.allowLocalNetwork": true,

  "chat.agent.sandbox.network.allowedDomains": [
    "repo.maven.apache.org",
    "registry.npmjs.org",

    "tools.vaadin.com",
    "maven.vaadin.com",
    "mcp.vaadin.com",
    "vaadin.com",

    "github.com",
    "api.github.com",
    "raw.githubusercontent.com",
    "objects.githubusercontent.com",
    "codeload.github.com"
  ],

  "chat.agent.sandbox.fileSystem.allowDevToolAccess": true,

  "chat.agent.sandbox.mcpServers": true,
  "chat.agent.sandbox.lspServers": true,

  "chat.agent.sandbox.credentials.authenticategit": true,
  "chat.agent.sandbox.credentials.authenticategh": true
}
```

A nonempty `allowedDomains` list limits network destinations to matching entries. Denied-domain rules, if configured, take precedence. `allowLocalNetwork` is separate from general outbound access.

This policy permits the main services needed by the development workflow:

- Maven Central for Java dependencies and plugins.
- npm for Vaadin frontend dependencies.
- Vaadin licensing and Maven services.
- Vaadin documentation and Directory MCP services.
- GitHub and its supporting content endpoints.

The exact list should be treated as a starting point. Builds can use additional repositories defined in a project’s `pom.xml`, Maven settings, npm configuration, or transitive tooling. Add a destination only after verifying which tool needs it.

Setting `allowUnsandboxedCommands` to false prevents the agent from requesting execution outside the sandbox. Without this setting, the default permits the agent to ask for such a bypass. Approving an unsandboxed command removes the sandbox’s filesystem and network restrictions for that operation.

Developer-tool access remains enabled because Maven, Node, package-manager configuration, and shared caches are part of the normal workflow. VS Code documents that this setting can expose tool directories, toolchain configuration, caches, and registry tokens, with shared build caches receiving read/write access. Disable it only if those paths are configured explicitly instead.

### Activating and verifying the sandbox

The workspace setting defines the default for *new sessions*. It does not retroactively change a session with an explicit sandbox selection. Open the permissions picker in a Copilot session and confirm that *Sandboxing for terminal is enabled*.

For a Dev Container session, enable sandboxing before creating the container. If the existing container was started without the required capabilities, recreate it with sandboxing enabled. VS Code adds the Docker options required for the sandbox automatically when starting a new sandboxed Dev Container session.

## Summary

A practical sandboxed Vaadin development environment can combine:

- a Windows-hosted or otherwise externally shared source repository;
- a Linux Docker development container;
- JetBrains Runtime for enhanced class redefinition;
- Maven and Node in the reproducible container image;
- Docker named volumes for Maven build output;
- a persistent Maven cache;
- Vaadin's Dev Loop CLI as the owner of the running development application; and
- agent instructions generated by the Dev Loop installation.

For single-module projects, the target volume can be almost completely generic. Multi-module Maven projects require explicit Docker mount declarations because the module topology must be known when Docker creates the container. Runtime initialization can still discover Maven modules automatically.

The result is a useful separation of responsibilities: *sources remain portable and shareable, generated build state stays inside Linux-native container storage, and the Vaadin Dev Loop gives both humans and coding agents an explicit edit → compile → runtime → live-result cycle.*

### References

[Vaadin Dev Loop CLI for AI agents and hot reload](https://vaadin.com/docs/latest/flow/configuration/live-reload/dev-loop-cli)

[Vaadin: Live Reload with HotswapAgent](https://vaadin.com/docs/latest/flow/configuration/live-reload/hotswap-agent)

[TatuLund/binclass-java example project](https://github.com/TatuLund/binclass-java)
