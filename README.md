# KW Folder Snapshot

## Purpose

Capture a timestamped snapshot of a directory's structure and file metadata. Recursively scans all files, records their size and last modified timestamp, and generates a markdown report. Useful for tracking changes over time, auditing directory contents, or comparing states before/after operations.

## Requirements

- Python 3.10+
- Windows or Linux
- No external dependencies

## Quick Start

```bash
python kw_folder_snapshot.py C:\Projects\MyApp
```

## Usage

```bash
python kw_folder_snapshot.py <path> [options]
```

### Options

- `path` - Path to the directory to snapshot (required, positional)
- `--verbose` - Print progress while scanning (shows each file as it's scanned)
- `--version` - Show tool version and exit

## Output

The tool creates a timestamped markdown file named `SNAPSHOT_YYYY-MM-DD_HH-MM-SS.md` in the target directory. The snapshot contains:

- Snapshot creation timestamp
- Root path that was scanned
- List of all files with their relative paths
- File size in bytes for each file
- Last modified timestamp for each file

Files are organized by relative path from the scan root and sorted alphabetically (case-insensitive). Snapshot files themselves (those starting with `SNAPSHOT_` and ending with `.md`) are automatically excluded from the listing.

## Safety Notes

- **Recursive scanning**: The tool scans all subdirectories within the target directory
- **Read-only operation**: The tool never modifies any existing files except creating the new snapshot file
- **No overwrite protection**: Each snapshot gets a unique timestamped filename, so previous snapshots are never overwritten
- **Permission errors**: Files or directories with denied permissions are skipped with warnings printed to stderr
- **Continues on errors**: If individual files cannot be read, the tool continues scanning and logs warnings

## Examples

### Create a snapshot of a project directory

```bash
python kw_folder_snapshot.py C:\Projects\MyApp
```

### Create a snapshot with verbose output

```bash
python kw_folder_snapshot.py C:\Projects\MyApp --verbose
```

### Snapshot the current directory

```bash
python kw_folder_snapshot.py .
```

### Create baseline snapshot before making changes

```bash
python kw_folder_snapshot.py C:\Projects\MyApp
```

### Create snapshot of a backup directory

```bash
python kw_folder_snapshot.py C:\Backups\ImportantFiles --verbose
```

### Snapshot a large directory structure

```bash
python kw_folder_snapshot.py C:\Source\LargeProject
```
