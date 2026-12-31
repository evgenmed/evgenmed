# Hi, I'm Eugene Medvedev

I work in IT operations and application support in Moscow. I troubleshoot production issues, automate routine checks, and build small experiments to understand why systems slow down.

## Featured project

### [PostgreSQL on ARM64 under CPU contention](https://github.com/evgenmed/pg-arm64-bench)

**Can a simple latency test predict how much a SQL query will slow down?**

I compared the time it takes two processes to exchange a single byte with the time PostgreSQL takes to scan a table held in memory. I ran two experiments on GitHub Actions, one with competing processes inside the same VM and another with processes competing for CPU time on the QEMU host.

The repository includes the scripts, workflows, and measurements so you can repeat both experiments. The write-up is in Russian.

## Tools I use

- **Application support** · Linux, OpenShift, WildFly, Dynatrace
- **Databases** · PostgreSQL, PgBouncer
- **Automation** · Bash, Ansible, Jenkins, GitHub Actions

Outside of work, I enjoy road cycling, running, cross-country skiing, and swimming.
