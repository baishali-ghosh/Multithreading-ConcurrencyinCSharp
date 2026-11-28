# Project README

## Overview

This repository contains multiple .NET applications demonstrating various programming concepts and problem-solving techniques, with a focus on multithreading and concurrency. All projects are built using .NET 8.0.

## Table of Contents

- [Project README](#project-readme)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [Projects](#projects)
  - [Getting Started](#getting-started)
    - [Cloning the Repository](#cloning-the-repository)
    - [Navigating to the Project Directory](#navigating-to-the-project-directory)
  - [Usage](#usage)
  - [Contributing](#contributing)
  - [License](#license)

## Projects

📋 **See [INDEX.md](INDEX.md) for status, progress and the full roadmap.** Each lab folder has its own `README.md` (concept, core APIs, how to run, things to try). New labs start from [docs/EXERCISE_TEMPLATE.md](docs/EXERCISE_TEMPLATE.md).

| SNo | Project Name | Description |
|--------------|-------------|-------------|
| 1 | [01-SimpleThreadsExample](01-SimpleThreadsExample/README.md) | Introduces basic thread creation and management in C#. |
| 2 | [02-SimulateWorkReductionWithThreads](02-SimulateWorkReductionWithThreads/README.md) | Demonstrates work distribution across multiple threads to reduce overall processing time. |
| 3 | [03-ProducerConsumerSimulation](03-ProducerConsumerSimulation/README.md) | Implements the classic producer-consumer problem, showcasing thread synchronization and communication. |
| 4 | [04-BoundedBlockingQueue](04-BoundedBlockingQueue/README.md) | Implements a thread-safe queue with a fixed capacity, demonstrating advanced synchronization techniques. |
| 5 | [05-ConnectionPoolWithBoundedQueue](05-ConnectionPoolWithBoundedQueue/README.md) | Illustrates a connection pool implementation using a bounded queue, demonstrating resource management in concurrent environments. |
| 6 | [06-ServerSentEventDemo](06-ServerSentEventDemo/README.md) | Streams Server-Sent Events from an async `HttpListener` server, with optional timeout. |
| 7 | [07-TPL](07-TPL/README.md) | Task Parallel Library basics and ThreadPool inspection. |
| 8 | [08-ConfigureAwait](08-ConfigureAwait/README.md) | Explores SynchronizationContext and `ConfigureAwait`. |
| 9 | [09-ValueTask](09-ValueTask/README.md) | Compares `ValueTask<T>` with `Task<T>` for synchronous fast paths. |
| 10 | [10-ImmutableCollections](10-ImmutableCollections/README.md) | Uses immutable collections for thread-safe undo stacks. |

## Getting Started

To get started with the projects, ensure you have the following prerequisites installed:

- [.NET SDK 8.0](https://dotnet.microsoft.com/download/dotnet/8.0)
- A code editor such as [Visual Studio](https://visualstudio.microsoft.com/) or [Visual Studio Code](https://code.visualstudio.com/)

### Cloning the Repository

Clone the repository to your local machine using the following command:

```bash
git clone https://github.com/yourusername/yourrepository.git
```

### Navigating to the Project Directory

Change to the project directory:

```bash
cd dotnetPractice
```


## Usage

To run any project, navigate to the respective project directory and use the following command:

```bash
dotnet run
```

For example, to run the SimpleThreadsExample:

```bash
cd 01-SimpleThreadsExample
dotnet run
```

## Contributing

Contributions are welcome! If you have suggestions for improvements or new features, please fork the repository and submit a pull request.

1. Fork the repository.
2. Create a new branch (`git checkout -b feature-branch`).
3. Make your changes and commit them (`git commit -m 'Add new feature'`).
4. Push to the branch (`git push origin feature-branch`).
5. Open a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
