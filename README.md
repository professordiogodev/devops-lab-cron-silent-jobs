<p align="center"><img src="assets/banner.svg" alt="Cron: Five Jobs That Never Ran" width="100%"></p>

| | |
|-|-|
| **Time** | 60-75 min |
| **Cost** | free |
| **You need** | Your Ubuntu environment (WSL with systemd, or an OrbStack machine) with sudo |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=812ada35" width="300" alt="A clock ticking while a scheduled job stays silent"></p>

**Briefing - Monday, five bosses, one server**

| Job | What it was meant to do | What it did |
|-----|-------------------------|-------------|
| 1 `report.sh` | write the report for Finance | nothing |
| 2 `backup-db` | back up the database | nothing |
| 3 the `stamp` line | write a date stamp to a log | nothing |
| 4 `greet.sh` | check which environment it runs in | nothing |
| 5 `import.sh` | import the new links from `data.csv` | nothing |

All five jobs are "installed" on the Clippy server. None has produced a single file. Cron did not complain once; it never does. Cron is the oldest scheduler on Linux and the quietest, and each job on this list fails for a **different** reason. Your weapon is evidence: find the cause, fix the job, and make every job **report its own failures** so the next silence is loud.

> [!IMPORTANT]
> **Your mission**
> - Find out why each of the five jobs does not run, with evidence
> - Understand how cron's environment differs from your own shell
> - Fix all five in one crontab file and make them **report their own failures**

**Time:** 60-75 min | **Cost:** free | **You need:** your Ubuntu environment with `sudo` and systemd. `sudo ./teardown.sh` removes the lab.

> [!NOTE]
> **New to cron?** Read "Before you start", then follow the parts in order. Every job in Part 2 comes with the exact command to reproduce it and the error you should see. Hints for the fixes are hidden behind "Show a hint".

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Before you start: how to read a cron line

**cron** is the program that runs commands on a schedule. A line in a file in `/etc/cron.d/` looks like this:

```text
*/5  2  *  *  1-5  clippy  /opt/clippy-jobs/report.sh >> /var/log/clippy-lab/report.log 2>&1
 |   |  |  |   |     |      |
 |   |  |  |   |     |      the command (everything until the end of the line)
 |   |  |  |   |     the user it runs as (only in /etc/cron.d files, not in a personal "crontab -e")
 |   |  |  |   day of week (0-7, 0 and 7 are Sunday; 1-5 is Monday to Friday)
 |   |  |  month (1-12)
 |   |  day of month (1-31)
 |   hour (0-23)
 minute (0-59)
```

`*` means "every", `*/5` means "every 5th". So `* * * * *` is "every minute": in this lab every job runs every minute, so you see results fast.

**The trap:** cron runs your command with almost nothing set up. No `PATH` like yours (so it finds fewer programs), none of your variables, it starts in the user's **home** folder (not where you are), and the character `%` means "new line" for cron. A command that works in your terminal can fail silently in cron. That is this lab.

**Redirection** (you will need it in Part 3): `>> FILE` appends the normal output to FILE, `2>&1` sends the error output to the same place. Together they make a silent job loud.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Set the scene

Fork this repository, clone your fork, go into its folder and run:

```bash
cd devops-lab-cron-silent-jobs
sudo ./setup.sh
```

It installs cron and five jobs in `/etc/cron.d/clippy-lab`. A copy is in `clippy-lab.cron` in this repo: **you edit that copy**, then install it with `sudo cp clippy-lab.cron /etc/cron.d/clippy-lab`. When a job succeeds it writes a line to `/var/log/clippy-lab/<name>.ok`.

Wait one minute (cron starts jobs at second 0 of every minute), then look in `/var/log/clippy-lab/`.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon

<p align="center"><img src="assets/gifs/recon.gif?v=388c835f" width="640" alt="Terminal recording: the cron file with its five jobs, and the cron log that shows jobs starting but not whether they worked"></p>

1. What did a minute of five jobs produce?

```bash
ls -l /var/log/clippy-lab/
```

Nothing at all: not one `.ok` file. Is that what you expected?

2. Read the jobs: `cat clippy-lab.cron`. Use the diagram above: when does each run, as which user, with which command?
3. Is cron itself running? `systemctl status cron` should say `active (running)`.
4. What does cron say about the jobs?

```bash
sudo journalctl -u cron --since "5 minutes ago"
```

You see lines like `(clippy) CMD (/opt/clippy-jobs/report.sh)`: cron **started** each job. Does the log tell you whether any job **succeeded**?

> [!NOTE]
> **Predict** The log shows the jobs were *started*. Does that mean they worked? Write down what you think the log can and cannot tell you.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Investigate: five jobs, five reasons

For each job, **reproduce the failure by hand as the same user, with cron's empty environment**. This long command does it: `sudo -u clippy` runs as the user `clippy`, `env -i` empties the environment, and the rest sets the few things cron sets:

```bash
sudo -u clippy env -i HOME=/opt/clippy-jobs SHELL=/bin/sh PATH=/usr/bin:/bin /bin/sh -c 'THE COMMAND'
```

Before each run below, `cd /opt/clippy-jobs` so you start in the same folder as cron (the user's home). Fill in a table as you go: job, error message, root cause, fix.

**Job 1, `report.sh`.**

```bash
cd /opt/clippy-jobs
sudo -u clippy env -i HOME=/opt/clippy-jobs SHELL=/bin/sh PATH=/usr/bin:/bin /bin/sh -c '/opt/clippy-jobs/report.sh'
```

```text
/bin/sh: 1: /opt/clippy-jobs/report.sh: Permission denied
```

What does `ls -l /opt/clippy-jobs/report.sh` say about the file? (Look for the `x` letters.)

**Job 2, `backup-db`.** Same command with `'backup-db'`:

```text
/bin/sh: 1: backup-db: not found
```

The shell looks for programs only in the folders listed in `PATH` (here `/usr/bin` and `/bin`). Where is the program? `ls /opt/clippy-jobs/bin`.

**Job 3, the `echo "stamp ..."` job.** Try it by hand, exactly as written in the file:

```bash
sudo -u clippy env -i HOME=/opt/clippy-jobs SHELL=/bin/sh PATH=/usr/bin:/bin /bin/sh -c 'echo "stamp $(date +%T) on $(date +%F)"'
```

It works! (`stamp 08:31:57 on 2026-11-30`.) And yet cron never wrote `stamp.ok`. The difference is not the environment: it is how **cron reads the line**. Look in `man 5 crontab` for the word "percent" (type `/percent` and `Enter` in the man page).

**Job 4, `greet.sh`.** With `'/opt/clippy-jobs/greet.sh'`:

```text
/opt/clippy-jobs/greet.sh: line 3: CLIPPY_ENV: unbound variable
```

It needs a variable. Where do variables come from in your shell (`echo $HOME`, `env`), and where in cron?

**Job 5, `import.sh`.** With `'/opt/clippy-jobs/import.sh'`, from `/opt/clippy-jobs`:

```text
wc: data.csv: No such file or directory
```

It reads `data.csv` without a folder in front, so it looks in the folder it **starts** in. Where is the file really? `find /opt/clippy-jobs -name data.csv`.

> [!WARNING]
> **Break it** Job 3 worked by hand and failed in cron; jobs 1, 2, 4 and 5 may well work when *you* run them in your normal shell (try one without `env -i`). Explain why "it works on my machine" is the standard sentence about cron.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Fix and make it loud

Edit `clippy-lab.cron` so all five jobs work. You may use:

- A `PATH=` line and other variable lines at the top of the file (they apply to every job below them)
- `chmod`, or running the script through `bash`
- Escaping `%` with a backslash: `\%`
- `cd /somewhere &&` in front of a command (`&&` means "and then, if it worked")
- `>> /var/log/clippy-lab/<name>.log 2>&1` so output and errors end up somewhere you can read

<details>
<summary>Show a hint for each job</summary>

1. Either make the file executable (`sudo chmod +x /opt/clippy-jobs/report.sh`) or run it as `bash /opt/clippy-jobs/report.sh`.
2. Put a line `PATH=/opt/clippy-jobs/bin:/usr/local/bin:/usr/bin:/bin` at the top of the file.
3. Write `\%T` and `\%F` instead of `%T` and `%F`.
4. Put a line `CLIPPY_ENV=production` at the top of the file.
5. Start the command with `cd /opt/clippy-jobs/data &&` and call the script with its full path.

</details>

Install it, then watch the folder fill up (`watch` repeats a command every 5 seconds; `Ctrl+C` stops it):

```bash
sudo cp clippy-lab.cron /etc/cron.d/clippy-lab
watch -n 5 'ls -l --time-style=+%T /var/log/clippy-lab/'
```

Within a minute you should see five `.ok` files, and their times change every minute. If one is missing, read its `.log` file (if you added the redirection) or go back to Part 2 for that job.

Rules: all five jobs stay scheduled every minute for this lab, they keep running as the `clippy` user, and at least one captures its output with `2>&1`.

> [!NOTE]
> **Think** What does `2>&1` mean, in order, one symbol at a time? What happens to a job's output when you leave it out (hint: `MAILTO`, and whether a mail server is installed)?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Schedule like a professional

Answer these on paper (they go in your submission), then test your expressions with a calculator such as `crontab.guru`:

1. Every weekday at 02:30.
2. Every 15 minutes between 09:00 and 17:00 on weekdays.
3. At 03:00 on the first day of every month.
4. Why is `*/90 * * * *` not "every 90 minutes"?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=2335443c" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 11 of 11"></p>

```bash
sudo ./verify.sh
```

It waits up to two and a half minutes for cron to fire, then checks each job's marker. Each line starts with `PASS` or `FAIL`; `FAIL  job 'greet' ran in the last minute` means that job still fails. Keep going until it ends with **ALL CHECKS PASSED**.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level up (optional)

- **flock.** Wrap a job in `flock -n /tmp/job.lock ...`. Why do long jobs need this, and what happens without it when one run takes longer than a minute?
- **systemd timers.** Rewrite the report job as `report.service` plus `report.timer`. What do you gain (logs in journald, `Persistent=`, `OnCalendar` syntax)?
- **Dead man's switch.** Make a job `curl` a monitoring URL when it succeeds. Why is "alert when nothing arrives" better than "alert on errors"?

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=65ff7450" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 4 of 4"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `sudo ./teardown.sh`. It removes the five jobs, their scripts, the logs and the `clippy` user.

Then run the proof:

```bash
sudo ./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `clippy-lab.cron`: your fixed crontab file, committed to the repo

**Questions to answer**

1. For each of the five jobs: what was the reason it never ran, which tool showed you (log, `journalctl`, manual run) and what was the fix?
2. Why is cron's environment different from your shell's? Name three things that are different and which job taught you each.
3. Explain the five fields of `* * * * *` and write the expression for "every weekday at 02:30" and for "every 15 minutes between 09:00 and 17:00".
4. Why is `>> file 2>&1` important in a cron job? What happens to the output when you leave it out?
5. Paste the output of `sudo ./verify.sh`. It must end with **ALL CHECKS PASSED**.
6. **Tear down.** Paste the output of `sudo ./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
