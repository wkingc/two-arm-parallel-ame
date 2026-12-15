# Overview

This is the code used to create the presentation at <a href="https://www.kingcopeland.com/two-arm-parallel-ame/" target="_blank">https://www.kingcopeland.com/two-arm-parallel-ame/</a>.

## Development container

With Docker running and the Dev Containers extension installed in VS Code,
open this folder and run **Dev Containers: Reopen in Container** from the
Command Palette. The first build installs Quarto and LaTeX, then restores
the R 4.6.2 project packages from `renv.lock`.

Run `codex` in the container terminal and sign in when prompted, or use
the included Codex extension in VS Code.

Run `sh render.sh` from the repository root to regenerate
`two_arm_parallel_ame.pdf`.
