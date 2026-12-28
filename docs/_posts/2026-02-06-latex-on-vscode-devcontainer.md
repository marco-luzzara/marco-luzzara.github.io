---
title: "Setting up Latex on VSCode with DevContainer"
categories:
  - vscode
  - latex
layout: single
tags:
  - vscode
  - Latex
  - Docker
---

In this post, we see how to setup VSCode to compile your Latex documents. DevContainer is necessary to avoid installing the Latex compiler directly on your host, but inside a container. 

## Devcontainer Initialization

Prepare a Dockerfile containing the Latex compiler. For simplicity, we are going to install the `texlive-full` package. Copy the below `Dockerfile` into the `.devcontainer` folder. 

```dockerfile
ARG BASE_IMAGE="ubuntu:24.04"
FROM ${BASE_IMAGE}

RUN <<EOF
    apt update
    apt install -y wget git make texlive-full
EOF

# additional packages
RUN <<EOF
    apt update
    # used to convert svg to pdf while rendering svg
    apt install -y inkscape
EOF

USER 1000
```

This image is available on DockerHub as `maluz/latex-vscode`.

Create the `.devcontainer/devcontainer.json` file with the following content (**replacing the devcontainer name**):

```json
{
    "name": "vscode-name-of-your-project",
    // Replace "image" section with the "build" section if you want to customize the Docker image
    "image": "maluz/latex-vscode",
    // "build": {
    //     "dockerfile": "Dockerfile"
    // },
    "customizations": {
        "vscode": {
            "extensions": ["james-yu.latex-workshop"],
            "settings": {
                "latex-workshop.latex.autoBuild.run": "onSave",
                "latex-workshop.latex.outDir": "output",
                "latex-workshop.latex.recipes": [
                    {
                        "name": "latexmk",
                        "tools": [
                            "latexmk"
                        ]
                    }
                ],
                "latex-workshop.latex.tools": [
                    {
                        "name": "latexmk",
                        "command": "latexmk",
                        "args": [
                            "-cd",
                            "-synctex=1",
                            "-interaction=nonstopmode",
                            "-file-line-error",
                            "-shell-escape", // for svg to pdf conversion
                            "-lualatex",
                            "-outdir=%OUTDIR%",
                            "%DIR%/main.tex"
                        ]
                    }
                ]
            }
        }
    }
}
```

When opened in a container, it will install the `Latex Workshop` extension and overwrite the default settings to:
- Use the `lualatex` compiler
- Copy the output files into the `output` folder
- Re-compile every time a file is tex file saved

Additionally, you could create a VSCode task to clean the output folder. Create the file `.vscode/tasks.json` and copy the following content:

```json
{
    // See https://go.microsoft.com/fwlink/?LinkId=733558
    // for the documentation about the tasks.json format
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Clean Latex output",
            "type": "shell",
            "command": "rm -rf output",
            "problemMatcher": []
        }
    ]
}
```

Set a shortcut for running a task (`workbench.action.tasks.runTask`).

---

## Add Zotero MCP

Zotero MCP allows VsCode to access your Zotero library through the local endpoint, which can be enabled by following [this guide](https://www.zotero.org/support/dev/web_api/v3/local_api). To install the MCP client inside devcontainer, create a `.devcontainer/Dockerfile` file with the following content:

```Dockerfile
FROM maluz/latex-vscode:latest

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

RUN <<EOF
    uv tool install zotero-mcp-server
    uv tool install zotero-mcp-server[pdf]
EOF
```

And modify the `devcontainer.json` file to use this new Dockerfile:

```json
{
    "name": "vscode-name-of-your-project",
    "build": {
        "dockerfile": "Dockerfile",
        "context": "."
    },
    "runArgs": ["--network=host"],
    ...
}
```

The network host is necessary to allow the container to access the Zotero MCP server running on the host machine. You could alternatively attach the extra host `host.docker.internal`.

Then add the following `.mcp.json` file to the workspace root folder:

```json
{
	"mcpServers": {
		"zotero": {
			"type": "stdio",
			"command": "zotero-mcp",
			"args": [
				"serve",
				"--transport",
				"stdio"
			],
			"env": {
				"ZOTERO_LOCAL": "true"
			}
		}
	}
}
```

---

## User Settings

In the devcontainer configuration, I have specified the `settings` option, which includes the directives useful to compile the Latex document and generate the PDF. This section is overridden by the `.vscode/settings.json` file, which is supposed to be project specific (as it is usually versioned), but it also contains preference-based options, such as auto-build the pdf on document save.

For this reason, a common practice is to keep only the `settings.json` file, removing the same settings in the devcontainer section, but rename that file to something like `settings.json.template`. This file can then be versioned, but each user should create its own `settings.json` starting from the template and customize the necessary options. The user-specific `settings.json` should not be versioned, so add it to `.gitignore`.

---

Aside from formatting shortcuts, two other shortcuts are noteworthy: 
- <kbd>Ctrl</kbd> + <kbd>click</kbd> on PDF viewer: move to pointed line in the editor
- <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>J</kbd> on Editor: move to the pointed line in the PDF viewer

See [this page](https://paulwintz.com/latex-in-vscode/) for other customizations.

<script>
  Array.from(document.links)
    .filter(link => link.hostname != window.location.hostname)
    .forEach(link => link.target = '_blank');
</script>

