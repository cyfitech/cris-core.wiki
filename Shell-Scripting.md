Always remember 5 things to do at the beginning of shell script:
1. Add shebang, i.e. (`#!/bin/bash`).
    - We're usually OK with bash for its wide availability, but still try to avoid bash-specific syntax.
    - `<<<` and `<()` is OK. They're bash syntax, not POSIX, but has a wide adoption by various shells, bringing in significant benefits, and not hard to replace if necessary.
        - `<<< "XXX"` is typically `printf '%s' "XXX" |`.
        - `<()` is "almost" `mktemp` + `trap`.
    - Don't use array and `[[]]`.
    - Be caution when using complex `${foo:bar}` and check if it's POSIX beforehand.
    - Use `/bin/sh`, the POSIX shell, for bootstrapping scenario, where bash may not be available.
2. `set -e`.
3. (If write ANYTHING or read from relpath) `cd "$(dirname "$0")"` to avoid leaking files, or with some `/..` at the end to the project root.
4. (If `&` is used for bg proc) `trap "trap - SIGTERM && kill -- -$$" SIGINT SIGTERM EXIT` to avoid zombie proc, and disarm by `trap - SIGTERM SIGINT EXIT` after joining.
5. `chmod +x` if the script is intended to be "called", not "sourced-only".