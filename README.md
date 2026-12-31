# Hi, I'm Eugene Medvedev

I work in IT operations and application support in Moscow. I troubleshoot production issues, automate routine checks, and build small experiments to understand why systems slow down.

## [PostgreSQL on ARM64 under CPU contention](https://github.com/evgenmed/pg-arm64-bench/blob/main/README.en.md)

Can a one-byte round trip between two processes predict how much a SQL query will slow down? I tested both under CPU load on GitHub Actions.

| Where processes competed for CPU time | Pipe latency | SQL query time |
|---|---:|---:|
| Inside the runner VM | 7.87× | **1.05×** |
| On the QEMU host, outside the guest | 5.83× | **4.47×** |

Each figure compares median time at peak load with that setup’s own baseline (five runs per condition, Python at `nice 19`, PostgreSQL at `nice 0`). The second setup used QEMU TCG software emulation.

**What I learned** · Pipe latency alone was a poor predictor of query time. I now pair the probe with a [SQL check](https://github.com/evgenmed/pg-arm64-bench/blob/main/README.en.md#monitor-your-own-vm) that verifies whether the data was in memory.

[Full experiment in English](https://github.com/evgenmed/pg-arm64-bench/blob/main/README.en.md) · [Описание на русском](https://github.com/evgenmed/pg-arm64-bench/blob/main/README.md)

## Private Android projects

| Project | What it does | Technologies |
| --- | --- | --- |
| **MediaSaver** | Saves media from shared links and converts WebM video for playback. | Java, yt-dlp, FFmpeg |
| **GmailCleaner** | Maps mailbox storage by Gmail label so users can see which messages take up space. | Java, IMAP, SQLite, JavaScript |
| **SleepinessMonitor** | Tracks daytime sleepiness offline with quick entries, reminders and charts for comparing ratings around meals. | Kotlin, Jetpack Compose, Room |
| **TInvestExporter** | Exports portfolios and transaction histories from the T-Invest API as JSON files in a ZIP archive. | Kotlin, REST, JSON, ZIP |

### In development

- **TDKRaceHelper** · I’m designing a cycling race navigator for finding checkpoints and planning routes. The project includes navigation specifications, Android UI resources and a Java starter app.
- **AlgoExpertAdvisor** · A Java and Gradle starter project for a trading app. The current build displays the app name and version. Trading functionality is still at the planning stage.

## Tools I use

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-326343?style=flat-square&logo=gnubash&logoColor=white)  
![OpenShift](https://img.shields.io/badge/OpenShift-C00?style=flat-square&logo=redhatopenshift&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-222222?style=flat-square&logo=ansible&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-B52B29?style=flat-square&logo=jenkins&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1765CB?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-C83B20?style=flat-square&logo=git&logoColor=white)

I also work with PgBouncer, WildFly and Dynatrace.

Outside of work, I enjoy road cycling, running, cross-country skiing, and swimming.
