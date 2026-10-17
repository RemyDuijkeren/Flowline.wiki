# Telemetry

Flowline sends crash reports and basic usage to me, its author, so I can fix failures without anyone
having to file an issue. It's on by default. The first run that sends says so, and it says so again
after every update.

```bash
pac telemetry disable          # turns it off for Flowline too, and it sticks
```

## What gets sent

Every run sends:

- The command name, its exit code and how long it took
- A timing for each phase the command goes through
- Your operating system, and the Flowline, .NET, PAC CLI and Git versions
- Whether you're on a CI agent
- The run's log lines
- When a run fails, the full error, including its stack trace

Anything that could name you or a client is replaced by a hash before it leaves: URLs, hostnames,
email addresses, solution names, Git branch names and the personal parts of file paths. Your machine
shows up as a random ID created on first use, not as its name or yours.

What a command did to an environment isn't sent. That means no component names, records or solution
contents.

## See what was sent

Flowline writes every run to a log file on your machine. The log lines it sends are the lines in
that file, hashed the same way. Only the phase timings and the random machine ID travel alongside
them. So when someone asks what Flowline sends about them, you can open the file and show them.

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
