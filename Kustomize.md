## What is Kustomize?

[Kustomize](https://kustomize.io/) is a native Kubernetes tool for customizing Kubernetes objects. Kustomize allows you to create custom configurations for Kubernetes objects without modifying the original YAML definition.

Kustomize uses overlays, which are directories that contain customized YAML files. Overlays can be used to customize existing Kubernetes objects or to add new objects.

<p align="center" style="margin-bottom: 16px; margin-top: 12px;">
<img src="img/header_templates.png" alt="kustomize template" height="400"></img>
</p>

## Benefits of Kustomize

Below are some of the benefits of Kustomize.

1. **Simplified Configuration Management**:  
Kustomize simplifies Kubernetes configuration management in a structured, modular way.

2. **Reusability**:  
Kustomize enables reusing a base configuration in multiple environments (e.g. development, staging, production), streamlining deployment and reducing configuration drift.

3. **Version Control**:  
Kustomize files are plain text files, allowing the use of a `git` repository for version control of Kubernetes configurations. This simplifies tracking changes and rolling back to previous versions when necessary.

4. **Template Free**:  
Kustomize offers a solution for customizing Kubernetes resource configuration without using templates and DSLs. It follows a purely declarative approach to configurations, using only raw YAML files.

5. **Extendability**:  
Kustomize has buil-in transformers to modify resources and It can be extended with a plug-in mechanism.

6. **Easier to Debug**  
YAML is easy to debug and understand when issues occur. Configurations are isolated, making it quick to find performance problems. You can compare performance to the base configuration and other variations.

## Best Practices

Here are some [Kustomize](https://github.com/kubernetes-sigs/kustomize) best practices:

1. **Establish a clear directory structure**:  
Organize your Kustomize project with distinct directories for base, overlays, components, patches, resources and secrets to enhance clarity and maintainability.

1. **Leverage base configurations**:  
Create a solid base configuration containing common resources that can be reused across different environments. This promotes code reusability and reduces redundancy.

2. **Embrace overlays**:  
Use overlays to customize base configurations for specific environments (development, staging, production) without modifying the base. This ensures configuration consistency and simplifies management.

3. **Utilize patches strategically**:  
Apply patches for fine-grained modifications to resources. Prioritize strategic merges for complex changes and patches for smaller adjustments.

4. **Adopt a modular approach**:  
Break down complex configurations into smaller, reusable components for better organization and maintainability.

5. **Consider using a version control system**:  
Manage Kustomize configurations effectively with a version control system like `Git` to track changes, collaborate, and revert modifications.

6. **Validate configurations rigorously**:  
Incorporate validation mechanisms to detect errors early in the development process and ensure configuration correctness.

7. **Prioritize security**:  
Handle sensitive information carefully using secrets management practices and avoid hardcoding credentials in configurations.

8. **Document your configurations**:  
Provide clear and concise documentation to facilitate understanding and maintenance.

9. **Consider using a linter**:  
Enforce consistent formatting and coding standards with a linter to improve code quality.
