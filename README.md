# Jenkins + Docker CI/CD Pipeline Lab

A university lab (PES University, Cloud Computing) that sets up a working **continuous integration pipeline** for a C++ application using Jenkins running inside Docker.

## Business problem

When code is built and tested by hand, bugs reach production easily and releases take longer. A CI pipeline builds and tests every change automatically, so problems show up within minutes of a commit instead of after deployment.

## What this repo demonstrates

- **A containerised build server.** It's a custom Jenkins image with the C++ toolchain baked in, so builds are the same on any machine.
- **Pipeline as code.** A declarative `Jenkinsfile` defines the Build → Test → Deploy stages, and it's version-controlled next to the application.
- **Upstream/downstream jobs.** The Build stage triggers a second Jenkins job.
- **Failure handling.** The Deploy stage fails on purpose (`exit 1`) to show how Jenkins reports a broken pipeline through its `post { failure { … } }` block.

## Repository structure

| Path | Purpose |
|---|---|
| `Jenkinsfile` | Declarative pipeline: compile `cs129.cpp`, run it, then a deliberately failing deploy stage |
| `Dockerfile/Dockerfile` | Extends `jenkins/jenkins:lts` and installs `make` and `g++` as root, then switches back to the `jenkins` user |
| `cs129.cpp` | Application compiled and run by the pipeline |
| `main/hello.cpp`, `main/Makefile` | Separate Make-based build target |

## Running it

```bash
# 1. Build and start Jenkins with the C++ toolchain
docker build -t jenkins-cpp ./Dockerfile
docker run -d -p 8080:8080 -p 50000:50000 --name jenkins jenkins-cpp

# 2. Open http://localhost:8080 and finish Jenkins setup
#    (initial password: docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword)

# 3. Create a Pipeline job that points at this repo. Jenkins picks up the Jenkinsfile automatically.
```

> The pipeline also triggers a job called `pes1ug20cs129-1`. Create that job, or remove the `build job:` line, before you run it.

## Tech stack

Jenkins · Docker · Groovy (declarative pipeline) · C++ / g++ · Make
