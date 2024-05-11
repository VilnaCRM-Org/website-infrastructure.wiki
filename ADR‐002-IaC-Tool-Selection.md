# ADR: IaC Tool Selection

- Status: Pending
- Deciders: [@Kravalg](https://github.com/Kravalg), [@YapieRT](https://github.com/YapieRT)
- Date: 2024-05-07

## Context and Problem Statement

In our organization, we have recognized the need to adopt Infrastructure as Code (IaC) to manage our cloud resources efficiently. After thorough research and evaluation, we have identified three primary contenders: Terraform, OpenTofu and Pulumi. Tools offer robust capabilities for defining and managing infrastructure, but each comes with its own set of features, advantages, and considerations.

## Decision Drivers

- Ease of Use
- Community and Support
- Compatibility and Integration
- Scalability and Performance
- Vendor Lock-in
- Feature Set and Ecosystem
- Security and Compliance
- Licensing

## Differences of Terraform, OpenTofu and Pulumi

### Terraform:

- Source-available
- Does not need any ‘external’ resource to work
- By default state, is managed by the user
- Designed to support the structure of large projects
- Uses proprietary DSL, HashiCorp Configuration Language (HCL) as its base
- Declarative language without the ability to step out of its constraints
- Encryption doesn’t come fully out-of-the-box
- The ability to support new cloud resources is not immediately guaranteed
- Doesn’t fully support Kubernetes outside of Core APIs and Helm
- Free to use, with restrictive commercial use. Paid offerings available.
- Owned by Hashicorp

### OpenTofu:

- Open Source
- Similar to Terraform, with some improvements
- Free to use
- Part of Linux Foundation

### Pulumi:

- Open Source
- Partially uses Terraform providers to discover cloud provider APIs
- By default, state is managed by Pulumi SaaS itself
- Due to its monolithic nature, it can struggle with large-scale projects
- Uses general purpose languages like Python or Golang
- Imperative language able to use abstractions and extended logic
- Everything is encrypted by default
- Same-day support for native providers, can also rely on Terraform modules
- Natively supports the full spectrum of Kubernetes resources, CRDs and has built-in Operator for deployments
- Allows you to write your own [tests](https://www.pulumi.com/blog/testing-your-infrastructure-as-code-with-pulumi/) or use tools such as - [kics](https://www.kics.io/index.html)
- Free to use
- Owned by Pulumi Corporation

## Consequences of each decisison

### Terraform:

- Pros:
  - Easy for use due to mature and wide adoption in the industry, with a large community and extensive documentation.
  - Declarative syntax allows for easy understanding and management of infrastructure as code.
  - Supports multiple cloud providers and third-party plugins, providing flexibility and scalability.
  - Terraform Enterprise offers additional features like collaboration, governance, and more advanced workflows for enterprise-level deployments.
- Cons:
  - Can have a steep learning curve for beginners, especially when dealing with complex infrastructures.
  - Limited support for imperative programming constructs, may pose challenges for certain use cases.
  - State management can become more complex in large-scale deployments, requiring careful planning and maintenance.
  - Due to limitation of licensing creates difficulties for commercial use.

### OpenTofu:

- Pros:
  - Offers a simpler and more lightweight alternative to Terraform, suitable for small to medium-sized projects.
  - With built-in support for GitOps workflows, enabling seamless integration with version control systems.
  - Provides a user-friendly interface and intuitive syntax, reducing the learning curve for new users.
  - Focuses on speed and efficiency, with fast execution times for provisioning resources.
- Cons:
  - Limited community support and ecosystem compared to Terraform, which may result in fewer available modules and integrations.
  - Relatively newer compared to Terraform, leading to potential stability and reliability concerns in production environments.
  - Currently supports fewer cloud providers and services, restricting options for multi-cloud deployments.

### Pulumi:

- Pros:
  - Employs familiar programming languages like Python, JavaScript, and TypeScript, allowing for greater flexibility and customization.
  - Enables full-stack infrastructure as code, facilitating the management of not only cloud resources but also application components and configurations.
  - Provides real-time feedback and validation, enhancing developer productivity and reducing errors.
  - Offers built-in support for modern development practices like unit testing, continuous integration, and deployment pipelines.
- Cons:
  - Learning curve may be steeper for people not familiar with the chosen programming language, especially in infrastructure-related contexts.
  - Relatively smaller community compared to Terraform, resulting in fewer resources and community-contributed modules.

## Decision

--

## Links

- [Offcial website of Terraform](https://www.terraform.io)
- [Offcial website of OpenTofu](https://opentofu.org)
- [Offcial website of Pulumi](https://www.pulumi.com)
