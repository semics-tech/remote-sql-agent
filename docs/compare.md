# Ways to manage SQL Server Agent jobs across many servers

Once you have more than a few SQL Servers, SSMS stops being enough for Agent jobs. This page compares the free ways to manage them together: multiserver administration (MSX/TSX), Central Management Servers, dbatools, and Remote SQL Agent (rsagent).

## Which one to use

- **The same job on many servers, and nothing else:** use MSX/TSX. It's built in, and needs no extra software.
- **Ad hoc queries across servers you can already reach:** use a Central Management Server.
- **You're happy in PowerShell and can reach every server:** use dbatools. It's mature, and it covers far more than Agent jobs.
- **Seeing and managing the jobs that already exist on every server, including ones behind firewalls:** this is what rsagent is for.
- **One or two servers:** stay with SSMS.

## Side by side

|                                       | MSX/TSX                                | Central Management Server         | dbatools                     | rsagent                                       |
| ------------------------------------- | -------------------------------------- | --------------------------------- | ---------------------------- | --------------------------------------------- |
| What it is                            | Part of SQL Server Agent               | A shared server list for SSMS     | PowerShell module            | A control plane, plus a worker for each server |
| Who opens the connection              | Each target polls the master           | Your machine, to every server     | Your machine, to every server | Each worker dials out to the control plane   |
| Inbound access to each server         | Not needed                             | Needed                            | Needed                       | Not needed                                    |
| Jobs that already exist on the server | Not covered, only jobs from the master | By querying `msdb`                | Yes                          | Yes                                           |
| Web dashboard                         | No                                     | No                                | No                           | Yes                                           |
| Shows when someone edits a job        | No                                     | No                                | Only if you script it        | Yes, with a diff                              |
| Search inside job steps everywhere    | No                                     | By querying `msdb`                | Yes, by script               | Yes                                           |
| Extra software to run                 | None                                   | None                              | PowerShell                   | A container, Postgres and the workers         |

## MSX/TSX in more detail

You create a job on a master server and choose its targets. Each target server [connects to the master periodically](https://learn.microsoft.com/en-us/ssms/agent/automated-administration-across-an-enterprise), downloads new jobs, runs them and reports back. Because the targets make the connection, it can work across firewalls if they can reach the master's SQL Server port.

Plan around these points from [Microsoft's documentation](https://learn.microsoft.com/en-us/ssms/agent/create-a-multiserver-environment):

- A target reports to one master only.
- The master should run your newest version of SQL Server. It supports the current version and the two before it.
- To rename a target server, you remove it from the master first and enlist it again afterwards.
- Encryption with certificate validation is on by default between master and targets, so certificates need to be in place.
- Azure SQL Managed Instance doesn't support it.

It's a way to distribute jobs. It won't tell you what is already running on each server.

## Where rsagent falls short

- **It's more to run.** You host a control plane and Postgres, and install a worker for each server.
- **The control plane is a single instance.** There's no high availability yet. If it goes down you lose the dashboard, but your jobs keep running.
- **It's version 0.x.** Breaking changes can land in minor versions.
- **It only does Agent jobs.** It isn't a performance monitor.
- **Your job definitions are stored unencrypted in Postgres**, so they can be searched. Protect the database and its backups if your job steps contain secrets.

The full list is in [Roadmap and known gaps](migration.md).

## What you get for that

- Every job on every server in one place, with step-level history.
- A new version and a diff when someone changes a job in SSMS.
- Search across every step, such as "which servers still mention `LEGACYFIN01`?"
- Read-only by default. Each worker enforces its own limit from a local file, so the control plane can't raise it.

SQL Server Agent still runs every job. If you uninstall rsagent, the jobs carry on and you lose the central view.

You can try it without touching a real server: the [demo](demo.md) starts SQL Server, sample jobs and the dashboard with one command.
