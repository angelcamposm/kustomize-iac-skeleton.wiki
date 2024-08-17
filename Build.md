To generate all overlays, simply run the `make build` command. This command leverages the [kustomize](https://github.com/kubernetes-sigs/kustomize) tool to manage the configurations effectively.

```bash
make build
```

When this command is executed, it will initiate a process to compile all the overlays located in the 'overlays/' directory and then place the resulting resources in the 'config/' directory.

```text
Check for installed tools
 - kustomize [OK]

Build all overlays for the project

Building DEV overlay
 - Create a config directory for the DEV overlay
 - Running kustomize build on dev overlay


Building PRO overlay
 - Create a config directory for the PRO overlay
 - Running kustomize build on pro overlay

>>> build process finished <<<
```