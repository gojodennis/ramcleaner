# RAM Cleaner

A simple CLI tool for Arch Linux that safely frees memory by dropping filesystem caches.

## What it does

- Shows current RAM usage
- Syncs filesystem to ensure data safety
- Drops PageCache, dentries, and inodes via `/proc/sys/vm/drop_caches`
- Shows RAM usage after cleaning with comparison

## Installation

```bash
git clone https://github.com/gojodennis/ramcleaner.git
cd ramcleaner
chmod +x ramcleaner

# Optional: make available system-wide
sudo ln -s $(pwd)/ramcleaner /usr/local/bin/ramcleaner
```

## Usage

```bash
./ramcleaner
```

The script automatically elevates to root if needed (required for writing to `/proc/sys/vm/drop_caches`).

### Example output

```
RAM before: 4523MB used
Syncing filesystem...
Dropping caches...
RAM after:  3102MB used
Freed:      1421MB
```

## How it works

The script writes `3` to `/proc/sys/vm/drop_caches`, which tells the kernel to drop:
- **1** - PageCache
- **2** - dentries and inodes
- **3** - all of the above

Before dropping caches, `sync` is called to flush any pending writes to disk, ensuring no data loss.

## Requirements

- Linux kernel (tested on Arch Linux)
- Root privileges (script auto-elevates via sudo)

## License

MIT
