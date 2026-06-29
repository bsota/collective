# Instant Local Dev for Parallel Agents

**Difficulty:** Intermediate
**Source:** Daniel's LunchTable.ai case study

---

## What It Is

A Docker Compose + Tilt setup that launches a full local copy of your application in ~30 seconds. When running parallel agents, each one needs its own running environment — instant local dev makes that practical.

## Why It Matters

If it takes 10 minutes to spin up a local environment, parallel agents are dead on arrival. You can't run 3–5 simultaneous agents if each one has to wait for a slow build. Daniel's team got full app launch down to ~30 seconds and CI/CD to 5–6 minutes using cached base images.

## How To Do It

### Core Stack

| Tool | Purpose |
|------|---------|
| **Docker Compose** | Define and run multi-container applications |
| **Tilt** | Orchestrate local dev environments with hot reload and port management |
| **LocalStack** | Mock AWS services locally (S3, SQS, DynamoDB, etc.) |
| **Cached base images** | Pre-built Docker images with dependencies already installed |

### Setup for Parallel Agents

1. **Port range customization** — Each Conductor workspace needs its own port range so local apps don't collide. Configure Tilt to accept a port offset parameter.

2. **Custom run scripts** — Each workspace should have a script that:
   - Pulls the latest cached base image
   - Starts Docker Compose with the workspace-specific port range
   - Waits for health checks
   - Reports ready

3. **Custom teardown scripts** — Clean up containers, volumes, and networks when a workspace is closed. Conductor can run these automatically.

4. **Docker layer caching** — Pre-build base images with all dependencies nightly. The per-workspace build only adds the application code on top.

### Performance Targets

| Metric | Target | Why |
|--------|--------|-----|
| Local app launch | ~30 seconds | Agents need fast feedback loops |
| CI/CD pipeline | 5–6 minutes | Agents should be able to verify their work quickly |
| Teardown | <10 seconds | Don't leave zombie containers when closing workspaces |

### Infrastructure as Code

Daniel's team used Terraform for all AWS infrastructure so Claude could generate and modify it without anyone touching the AWS console directly. This is important for parallel agents — if infrastructure changes require manual console work, they become a serialization bottleneck.

## What to Watch Out For

- **Resource limits.** Running 3–5 full application stacks simultaneously requires decent hardware. Monitor CPU and memory.
- **Port conflicts.** The most common failure mode is two workspaces trying to bind the same port. Automate port assignment.
- **Stale caches.** If your cached base images get out of date, agents will hit dependency errors. Rebuild nightly.
- **Network isolation.** Make sure each workspace's containers can't accidentally talk to another workspace's containers.

## Related Techniques

- [Parallel Agents with Conductor](parallel-agents-with-conductor.md) — The orchestration tool that runs on top of this setup
- [Test Harnesses as AI Bumpers](test-harnesses-as-ai-bumpers.md) — What validates the output from each local environment
