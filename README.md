![banner](.github/banner.png)

A zero-friction tool for streaming compressed remote backups that leverages your existing SSH environment to eliminate redundant configuration.

## Features

- **Streaming Compression**: Supports zstd, gzip, xz, lz4, bzip2, zip or uncompressed streams.
- **SSH Native**: Leverages your existing `~/.ssh/config` and `~/.ssh/known_hosts`.
- **Files or Commands**: Back up selected files as a tar archive or the output of any remote command.
- **Atomic Writes**: Streams into a `.partial` file and only exposes the completed backup after an atomic rename.
- **Multiple Tasks per Host**: Define several backup jobs against the same SSH host, each with its own `name`, source and pre/post scripts.
- **Optional Tasks**: Disable jobs from automatic runs while keeping them available for explicit invocation.
- **Exclusion Support**: Easily exclude specific directories or files using the `!` prefix.
- **Real-time Stats**: Shows write speed and total progress during the transfer.
- **Optional Encryption**: Encrypt your backups with a password using [age](https://github.com/FiloSottile/age).

## Installation

You can bootstrap **getup** with a single command. This script will detect your OS and CPU (`amd64`/`arm64`), download the correct binary and install it to `/usr/local/bin/getup`.

```bash
curl -sL https://src.ws2.sh/getup/install.sh | sh
```

### Binary
Download the latest prebuilt version for your platform from the [releases](https://github.com/coalaura/getup/releases/latest) page.

### Build from source
Requires Go 1.27.5+.

```bash
git clone https://github.com/coalaura/getup.git
cd getup
go build -o getup .
```

## Configuration

The tool looks for a YAML configuration file at `~/.config/getup.yml`.

```yaml
password: "" # Optional password to encrypt backups using age
tasks:
  - server: web-server            # Matches entry in ~/.ssh/config
    name: web-files               # Used for the archive filename (falls back to server if omitted)
    target: /local/backups        # Local directory to store archives
    compression: zstd             # Optional; defaults to zstd
    compression-level: 3          # Optional; uses the algorithm's native level
    pre:                          # Optional commands to run before backup
      - "systemctl stop nginx"
      - "docker pause myapp"
    post:                         # Optional commands to run after backup
      - "docker unpause myapp"
      - "systemctl start nginx"
    ignore-failed-read: false     # Optional; allow missing, unreadable or changing files in tar backups
    files:
      - /etc/nginx                # Include directory
      - /var/www
      - "!/var/www/cache"         # Exclude directory (prefix with !)
      - /root/.bashrc             # Include specific file

  - server: web-server            # Same host, different job
    name: web-mysql
    disabled: true                # Skip unless explicitly requested by name
    target: /local/backups
    pre:
      - "systemctl stop mysql"
    post:
      - "systemctl start mysql"
    files:
      - /var/lib/mysql

  - server: web-server
    name: web-mysql-dump
    target: /local/backups
    command: "mysqldump --all-databases" # Compressed command output; cannot be combined with files
```

| Field               | Required | Description |
|---------------------|----------|-------------|
| `server`            | yes      | Hostname as defined in `~/.ssh/config` |
| `target`            | yes      | Local directory for the resulting archive |
| `name`              | no       | Job label used in the archive filename; defaults to `server` |
| `disabled`          | no       | Skip the task when running without names; defaults to `false` |
| `files`             | yes      | Paths to include; prefix with `!` to exclude; if empty `command` is required |
| `ignore-failed-read` | no       | For `files` tasks, allow tar to continue past missing, unreadable or changing files; defaults to `false` |
| `command`           | yes      | Command whose standard output is backed up; cannot be combined with `files`; if empty `files` is required |
| `compression`       | no       | `none`, `zstd`, `gzip`, `xz`, `lz4`, `bzip2` or `zip`; defaults to `zstd` |
| `compression-level` | no       | Native level for the selected algorithm; defaults to 3 (zstd), 6 (gzip/xz/zip), 1 (lz4) or 9 (bzip2) |
| `pre`               | no       | Commands run on the remote host before the backup |
| `post`              | no       | Commands run on the remote host after the backup |

SSH uses the configured `IdentityFile` order, or tries hybrid identities such as `~/.ssh/id_mldsa44_ed25519` before classical keys when none are specified. Host keys must be trusted in `~/.ssh/known_hosts`. Set `GETUP_DEBUG=1` to log the negotiated SSH key exchange, host key algorithm and ciphers.

Each task uses one SSH session. Output from `pre` and `post` commands is sent to stderr so stdout remains an archive-only stream. Once `pre` begins, `post` is attempted as cleanup even if a pre command or the backup pipeline fails. Missing remote prerequisites fail before either lifecycle stage runs.

Pre commands run sequentially and the archive pipeline starts only after all of them exit successfully. Scripts that launch background work must wait for it before exiting. Transfer progress and local encryption start when archive data arrives; script output is consumed separately and its display can lag behind transfer progress.

### Backing up live data

By default, if a file or directory changes while `tar` reads it, `tar` reports `file changed as we read it` and exits with status 1. Getup runs the `post` commands and removes the `.partial` archive rather than publishing a potentially inconsistent backup. This commonly happens when archiving an active database's data directory, such as ClickHouse's `store` directory.

To accept a best-effort archive for a `files` task despite these changes, set `ignore-failed-read: true` on that task. This passes GNU tar's `--ignore-failed-read` and treats tar status 1 as success, including on versions that still return 1 for changed files with that flag. Tar warnings remain visible; tar statuses 2 and above, compression failures and write errors still fail the backup. Missing or unreadable files can be omitted, so the archive may be incomplete or inconsistent. Use this option only when that tradeoff is acceptable. The remote `tar` must support `--ignore-failed-read`.

For file-based backups, stop writes for the duration of the archive, for example by stopping and restarting a systemd-managed ClickHouse server:

```yaml
pre:
  - "systemctl stop clickhouse-server"
post:
  - "systemctl start clickhouse-server"
files:
  - /var/lib/clickhouse
```

If stopping the database is not practical, use a database-native backup or filesystem snapshot instead of archiving the live data directory. Exclude that directory from any other file-based task using `!/path/to/data`. Suppressing tar's warning alone does not make a live database archive consistent.

## Usage

Run with no arguments to process every enabled task in your config:

```bash
getup
```

Pass one or more task names to run only those jobs (matched case-insensitively against each task's `name` or `server` if `name` is omitted):

```bash
getup web-files
getup web-files web-mysql
```

Use `*` to match zero or more characters in a task name. Quote patterns to prevent your shell from expanding them as local filenames:

```bash
getup 'example-*'
getup '*-logs' web-files
```

For tasks named `example`, `example-logs` and `example-config`, `getup 'example-*'` runs only `example-logs` and `example-config`. Patterns are case-insensitive; `*` is the only wildcard.

Prefix a name or pattern with `!` to exclude matching tasks. Exclusions always win, regardless of argument order. Use single quotes to prevent shell expansion of `!` and `*`:

```bash
getup 'example-*' '!example-l*'
getup 'example-*' '!example-logs'
getup '!*-logs'
```

The first command selects `example-config` but excludes `example-logs` and `example-legacy`. With only exclusions, Getup runs all enabled tasks except those excluded.

Tasks are still run once each in the order they appear in the config, even if multiple arguments match. Unknown names and unmatched patterns are ignored. Tasks with `disabled: true` are skipped unless selected by an inclusion argument; exclusions still apply.

### Output Format
File archives are saved using the format `{name}-{timestamp}.tar.{extension}`. Command output is saved as `{name}-{timestamp}.{extension}`. Uncompressed file tasks use `.tar`; uncompressed command tasks have no extension.

If `name` is omitted, `server` is used instead. With a password set, `.age` is appended to either extension. Backups are written with an additional `.partial` suffix and atomically renamed when complete.

## Requirements

- **Local**: `getup` binary.
- **Remote**: `bash` and the configured compression command must be available in the shell path. File-based tasks also require `tar`.
