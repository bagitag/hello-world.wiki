
**CI**: Continuous Integration is the practice of merging all developers' changes to a shared central repository as often as possible after successful build and automated tests. The goal of CI is to maintain a reliable approach to building and releasing software by promoting collaboration, automation, and short feedback cycles. 

**CD**: Continuous Delivery ensures the code is always in a deployable state and can be quickly released with the help of the automated release process based on a manual trigger.

**CD**: Continuous Deployment is a practice in which changes that met all requirements are released through automated deployments.


## Advantages
* Velocity:
  1. Automating manual tasks frees developers up to focus on higher level testing activities.
  2. Shorter review time: sharing code frequently with the team ensures everyone is building on the same foundation, and results in faster code reviews.
  3. It can speed up software release cycle without compromising quality.
  4. Shorter time to market: helps keep up with the competition and test your innovations with users early and often.
* Better code quality:
  1. Automated steps: code analysis and tests help to improve quality.
  2. Faster bug fixes: committing changes regularly means small number of code changes, making it much easier to identify the cause of an issue.
  3. Metrics and feedbacks: build times, test coverage, defect rates helps you identify areas that might need attention.
* Collaboration and communication: DevOps is also about building a collaborative culture, it helps breaking down barriers between teams and encouraging more communication. 
* Low-risk deployments: teams get rapid feedback on their latest work by merging the code continuously, so they can address any errors that arise early on. 

## What is a CI tool?
A CI tool is a platform that automates the process of building, testing, and publishing software. They integrate with your version control system so can fetch the latest changes from your repository.
Most CI tools consist of a **central server** (often known as a build server) and one or more **build agents** (or runners) that run on separate machines. The build server provides a UI for configuring your build and test pipelines, stores the details of each job, and initiates each pipeline run.
The build, test, and other tasks are distributed to the build agents by the build server. If multiple build agents are available, multiple pipelines can run at the same time, and tasks from the same pipeline can be run in parallel.

## Best Practices

* **Use source (aka version) control**: is absolutely essential, the first step is getting everything in it and everyone using it.
* **Commit early, commit often**: by shipping smaller updates more frequently, you can receive and keep track of feedback on every change.
* **Build your solution on every commit**: trigger the build automatically on a CI server and check the results.
* **Keep your builds green**: implement automated tests to run every time new code is committed for rapid feedback.
* **Make it the only way to deploy to production**: do not skip steps, sticking to the routine can help you avoid issues.
* **Build once**: by promoting the same build artefact through the pipeline can you have confidence that it has passed all prior stages. 
* **Store configuration in source control**: keep configuration files in source control ensures the deployments are consistent and repeatable.


## CI/CD Tools

**GitHub Actions**: can initiate workflows from events in GitHub, such as pushing to a branch or opening a pull request. It is limited to source code hosted in GitHub repositories.

**Jenkins**: the most popular of the open-source platform with an active community providing support and maintenance. It can be integrated with all major version control systems, and has a wide range of community-supported plugins.

**GitLab CI**: primarily designed for GitLab-hosted repos, it can also be integrated with GitHub, Bitbucket, and other Git servers. In addition to the hosted build runners, you can run builds on your own runners at no extra cost.