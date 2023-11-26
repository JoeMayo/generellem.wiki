## What is Generellem?

Generellem is a service that lets anyone use their own data with a Large Language Model (LLM). It comes as 2 products:

1. An open-source product. This lets developers join a community, contribute to the project, and use the software themselves. If you're interested in using the open source, check out the GitHub repository and join in.
2. A commercial SaaS product. This allows companies to quickly use the service and have a subscription for help and support. If you're interested in the commercial offering, visit the [Generellem Website](https://generellem.ai/) and sign up.

>Note: This is a new project and will evolve as the community increasingly participates and customers provide feedback.

## Characteristics

Characteristics are the guiding principles of the architecture. There are many potential characteristics. However, the ones listed here have a strong influence on how the entire project evolves.

### Adaptability

Generellem is essentially a Plug-In architecture, which by its nature requires adaptability. The core system uses Inversion of Control (IoC) to specify interchangeable dependencies to system services. The system will have built-in services for search, Retrieval-Augmented Generation (RAG), and LLMs. However, those are based on interfaces that anyone can implement with their own service. In time, Generellem will grow and people can contribute new service implementations. Adaptability is built-in from day 1.

### Maintainability

With a lot of potential contributors and a continuously growing code base, maintainability becomes ever more important. Developers need a way to approach the code and find what they need, fix bugs quickly, and easily add new features. Here are a few concepts that contribute to that:

1. Coding standards
2. Reviews
3. SOLID Principles
4. Minimizing technical dept

While no code base is perfect, making maintainability a first-class characteristic sets a North star to follow.

### Reliability

The quality has to be top-notch and the software can't crash. Although there will be times when we have issues with 3rd party service availability, network, or infrastructure issues (things that are always unpredictable), the Generellem software itself shouldn't crash. We can accomplish this by using proven techniques to manage quality:

1. Unit tests
2. Integration testing
3. Using tools like Polly for resiliency
4. Document potential exceptions

That said, Generellem is a library that other applications use. If Generellem throws an exception, it's up the consuming application to handle those exceptions.

### Other Characteristics

There are many more characteristics that could be addressed. However, many are enterprise features that are external to the core Generellem library. For example, scalability can be achieved through cloud deployments. You can have security by providing secure configuration for keys. Other characteristics, such as usability aren't applicable to a class library.

>Note: These things can change in time and we should be open to new ideas.

## Overview

## Components

## Deployment

## Governance 