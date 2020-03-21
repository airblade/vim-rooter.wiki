Root directory contains:

- a known file (e.g. `Rakefile`)
- a known directory (e.g. `.git/`)
- a known symlink directory (e.g. `foo/ -> /some/path/`)
- a known symlink file (e.g. `bar.txt -> /some/file.txt`)
- a file matching a pattern (e.g. `*.sln`)
- a directory matching a pattern ?
- a known subdirectory file (e.g. `build/env.sh`)

Search:

- first match (depth-first)
- nearest match (breadth-first)
