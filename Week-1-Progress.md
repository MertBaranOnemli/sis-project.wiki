# Week 1 – Project Start and Planning

**Goal:** repository, accounts, environment, plan, skeletons.

## Done
- Public repository created with `main` and `develop`, changes made on `feature/*` branches
- Branch protection on `main` and `develop` (pull request required)
- Milestones for Week 1–3 and a GitHub Projects board with the Week 1 issues
- Initial README.md

## In review
- Pull request 5: LICENSE (MIT), .gitignore, pull request and issue templates
- Pull request 6: `start.sh` / `stop.sh` skeletons, `Dockerfile` skeleton, minimal C++ `main.cpp` + CMake
- Pull request 8: GitHub Actions CI workflow (planned for Week 3, started early)

## Checked in GitHub Actions (Ubuntu 24.04)
- shellcheck reports no issues
- C++ project builds with warnings treated as errors
- Docker image builds and runs
- start.sh twice and stop.sh once (skeletons only print TODO steps)

## Still open
- Local development environment: Ubuntu, Docker, g++, CMake, libpqxx, shellcheck
- Docker Hub link

## Decisions
- Ubuntu 24.04 base image
- C++17
- CMake instead of Makefile

## Next week
- PostgreSQL container, app Dockerfile, network, volume, pg_isready, start/stop/status, first Docker Hub push
