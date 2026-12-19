## Developing with Visual Studio Code + devcontainer

The easiest way to get started with custom integration development is to use Visual Studio Code with devcontainers. This approach will create a preconfigured development environment with all the tools you need.

The container uses Python 3.14. On creation, `scripts/setup` installs the dev, test, and style requirements (`requirements_dev.txt`, `requirements_test.txt`, `requirements_style.txt`) plus the system packages needed by Home Assistant.

In the container you can run a dedicated Home Assistant core instance with your custom component code. You can configure this instance by updating the `./config/configuration.yaml` file (the `config/` directory is created by `scripts/develop` if absent).

**Prerequisites**

- [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- Docker
  -  For Linux, macOS, or Windows 10 Pro/Enterprise/Education use the [current release version of Docker](https://docs.docker.com/install/)
  -   Windows 10 Home requires [WSL 2](https://docs.microsoft.com/windows/wsl/wsl2-install) and the current Edge version of Docker Desktop (see instructions [here](https://docs.docker.com/docker-for-windows/wsl-tech-preview/)). This can also be used for Windows Pro/Enterprise/Education.
- [Visual Studio code](https://code.visualstudio.com/)
- [Dev Containers (VS Code Extension)][extension-link]

[More info about requirements and devcontainer in general](https://code.visualstudio.com/docs/remote/containers#_getting-started)

[extension-link]: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers

**Getting started:**

1. Fork the repository.
2. Clone the repository to your computer.
3. Open the repository using Visual Studio code.

When you open this repository with Visual Studio code you are asked to "Reopen in Container", this will start the build of the container.

_If you don't see this notification, open the command palette and select `Remote-Containers: Reopen Folder in Container`._

### Tasks

The devcontainer comes with some useful tasks to help you with development, you can start these tasks by opening the command palette and select `Tasks: Run Task` then select the task you want to run.

When a task is currently running (like `Run Home Assistant on port 8123` for the docs), it can be restarted by opening the command palette and selecting `Tasks: Restart Running Task`, then select the task you want to restart.

The available tasks are:

Task | Description
-- | --
Run Home Assistant on port 8123 | Launch Home Assistant via `scripts/develop` with your custom component code and the configuration defined in `config/configuration.yaml`.

### Tests and formatting

Run the test suite with `python3 -m pytest tests` and format the code with `black .`.

### Step by Step debugging

With the development container,
you can test your custom component in Home Assistant with step by step debugging.

Use the existing `Debug Home Assistant` launch configuration to start Home Assistant with the debugger attached, using the `config/` directory. The `Debug Tests` launch configuration debugs the currently open test file.

For more information, look at the [Home Assistant debugging documentation](https://www.home-assistant.io/docs/development/debugging/) and [the Remote Python Debugger integration documentation](https://www.home-assistant.io/integrations/debugpy/).

### Claude Code extension

The devcontainer installs the Claude Code VS Code extension (`anthropic.claude-code`) and forwards the `OPPER_API_KEY` environment variable from your host machine (`remoteEnv` in `.devcontainer/devcontainer.json`). Set `OPPER_API_KEY` on the host before starting the container.

Put machine-specific Claude Code configuration in `.claude/settings.local.json` (this file is gitignored). Example configuration:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.opper.ai/v3/compat",
    "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": "1",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5-5",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-v4.1-flash-1214"
  },
  "apiKeyHelper": "sh -c 'printf %s $OPPER_API_KEY'",
  "model": "deepseek-v4.1-flash-1214",
  "effortLevel": "medium"
}
```

Adjust `ANTHROPIC_BASE_URL`, model names, and `apiKeyHelper` to match your Claude Code provider. If you use the Anthropic API directly, remove `ANTHROPIC_BASE_URL` and configure authentication as usual (for example via `ANTHROPIC_API_KEY`).
