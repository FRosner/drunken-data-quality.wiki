## Data Science

There are two important requirements of (data) science:

- Correctness
- Reproducibility

The modern research community developed techniques to address these requirements.

#### Correctness

**High Level**

- [Scientific method](https://en.wikipedia.org/wiki/Scientific_method)
- [Peer review](https://en.wikipedia.org/wiki/Peer_review)

**Low Level**

- A/B testing
- ?

#### Reproducibility

**High Level**

- [Scientific publications](https://en.wikipedia.org/wiki/Academic_publishing)

**Low Level**

- ?

How do we address the low level requirements?

## Software Engineering

There are two important requirements of (software) engineering:

- Correctness (of the program)
- Reproducibility (of the build process)

There are also others like extensibility, maintainability, etc. but we will not address them here. What do good software engineers do to address these requirements?

#### Correctness

**High Level**

- Quality assurance
- Beta testing
- User feedback (bug reports etc.)

**Low Level**

- Type checking
- Automated testing (unit tests, integration tests, etc.)
- Functional programming (immutability, side-effect free functions, etc.)

#### Reproducibility

**High Level**

- Release management and version control

**Low Level**

- Continuous integration
- Build definitions
- Dependency management
- Namespaces
- Version control

## Data Science 2.0

Data ≈ Code (data is as important as code)

### Correctness

- "Type" sanity checks (feeding data into a model that assumes a specific distribution should enforce a test / trigger a warning from the "compiler")
- Automated data quality checks (documents the expected behaviour of a transformation and makes sure that the transformation still works after changing the version of the data)

### Reproducibility

- Versioning of data
- Immutability of data
- Namespaces of data