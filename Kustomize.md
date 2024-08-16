# What is Kustomize?

[Kustomize](https://kustomize.io/) is a native Kubernetes tool for customizing Kubernetes objects. Kustomize allows you to create custom configurations for Kubernetes objects without modifying the original YAML definition.

Kustomize uses overlays, which are directories that contain customized YAML files. Overlays can be used to customize existing Kubernetes objects or to add new objects.

<p align="center" style="margin-bottom: 16px; margin-top: 12px;">
<img src="img/header_templates.png" alt="kustomize template" height="400"></img>
</p>

# Benefits of Kustomize

Below are some of the benefits of Kustomize.

1. **Simplified Configuration Management**:  
Kustomize is easy to use and allows you to manage and customize your Kubernetes configurations in a structured and modular way.

2. **Reusability**:  
Kustomize allows you to reuse one base file across all of your environments (development, staging, production) and then overlay unique specifications for each.

3. **Version Control**:  
Kustomize files are plain text files, so you can use a `git` repository to version control your Kubernetes configurations, making it easier to track changes and roll back to previous versions when necessary.

4. **Template Free**:  
Kustomize provides a solution for customizing Kubernetes resource configuration free from templates and DSLs. Only raw `YAML` files.

5. **Extendability**:  
Kustomize has buil-in transformers to modify resources and It can be extended with a plug-in mechanism.

6. **Easier to Debug**  
YAML itself is easy to understand and debug when things go wrong. Pair that with the fact that your configurations are isolated in patches, and you’ll be able to triangulate the root cause of performance issues in no time. Simply compare performance to your base configuration and any other variations that are running.