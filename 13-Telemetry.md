# Telemetry

Flowline sends crash reports and basic usage to me, its author, so I can fix failures without anyone
having to file an issue. It's on by default. The first run that sends says so, and it says so again
after every update.

```bash
pac telemetry disable          # turns it off for Flowline too, and it sticks
```

## What gets sent

Every run sends:

- The command you typed, with secrets removed, its exit code and how long it took
- A timing for each phase the command goes through
- Your operating system, and the Flowline, .NET, PAC CLI and Git versions
- Whether you're on a CI agent, and which one
- Your project folder, solution name and Git branch
- Which environments your project configures, and their URLs
- The run's log lines
- When a run fails, the full error, including its stack trace

Anything that could name you or a client is replaced by a hash before it leaves: URLs, hostnames,
email addresses, solution names, Git branch names and the personal parts of file paths. Your machine
shows up as a random ID created on first use.

Everything Flowline prints goes into the log, so the log lines include what a command reports. A
component name it prints, like the flow you just turned off, is sent as printed.

## See what was sent

Flowline writes every run to a log file on your machine, and that file is what it sends. Every line
in it goes out, hashed exactly as you see it there. So when someone asks what Flowline
sends about them, you can open the file and show them.

When a command fails, it prints where the file is:

```bash
flowline deploy prod           # on failure, prints: Log: /path/to/the/log
```

If you find anything in that file that shouldn't leave your machine, like a client name, a URL or a
person's name, please [open an issue](https://github.com/RemyDuijkeren/Flowline/issues). I treat
that as a bug.

## Turn it off

`pac telemetry disable` turns it off for PAC CLI and Flowline together, for your user, for good.

On a CI agent or in a shell, set either of these to `1`, `true` or `yes`:

```bash
export FLOWLINE_TELEMETRY_OPTOUT=1     # Flowline only
export PP_TOOLS_TELEMETRY_OPTOUT=1     # PAC CLI's switch, which Flowline honours too
```
