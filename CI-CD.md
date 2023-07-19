## What is a CI tool?
CI stands for **Continuous Integration**. A CI tool is a platform that automates the process of building, testing, and publishing software. They integrate with your version control system so can fetch the latest changes from your repository.
Most CI tools consist of a **central server** (often known as a build server) and one or more **build agents** (or runners) that run on separate machines. The build server provides a UI for configuring your build and test pipelines, stores the details of each job, and initiates each pipeline run.
The build, test, and other tasks are distributed to the build agents by the build server. If multiple build agents are available, multiple pipelines can run at the same time, and tasks from the same pipeline can be run in parallel.

## CI/CD Tools

**GitHub Actions**: can initiate workflows from events in GitHub, such as pushing to a branch or opening a pull request. It is limited to source code hosted in GitHub repositories.

**Jenkins**: the most popular of the open-source platform with an active community providing support and maintenance. It can be integrated with all major version control systems, and has a wide range of community-supported plugins.

**GitLab CI**: primarily designed for GitLab-hosted repos, it can also be integrated with GitHub, Bitbucket, and other Git servers. In addition to the hosted build runners, you can run builds on your own runners at no extra cost.