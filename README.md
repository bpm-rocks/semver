BPM Library: SemVer
===================

Validate and compare [Semantic Versioning 2.0.0](https://semver.org/) versions and match them against npm-style version ranges, in pure Bash. Uses [bpm](https://github.com/bpm-rocks/bpm) for packaging.

Only Bash builtins are used (no `awk`, `sed`, `grep`, `expr` or any other program), it works in Bash 3.2 and newer, and the library has no dependencies, so it is small enough to be bundled into other tools.

    #!/usr/bin/env bash
    . bpm
    bpm::include semver

    version=3.1.0

    if semver::satisfies "$version" '^2.1.0 || ^3.0.0'; then
        echo "Supported"
    fi

    semver::compare result 1.10.0 1.9.0
    echo "$result"  # 1


Installation
============

Add to your `bpm.ini` file the following dependency.

    [dependencies]
    semver=*

Run `bpm install` to add the library. Finally, use it in your scripts.

    #!/usr/bin/env bash
    . bpm
    bpm::include semver

Without bpm, copy `libsemver` next to your script and source it. With [bpkg](https://github.com/bpkg/bpkg), `bpkg install bpm-rocks/semver`.


Versions
========

A version is `MAJOR.MINOR.PATCH`, optionally followed by a prerelease (`-alpha.1`) and build metadata (`+build.5`), as defined by [Semantic Versioning 2.0.0](https://semver.org/). Numbers have no leading zeros. A leading `v` (`v1.2.3`) is allowed everywhere.

Versions are ordered by major, minor and patch number, then by prerelease (section 11 of the specification):

* A version without a prerelease is higher than the same version with one: `1.0.0-rc.1 < 1.0.0`.
* Prerelease identifiers are compared one by one, from left to right. Identifiers made only of digits are compared as numbers (`beta.2 < beta.11`), others in ASCII order (`RC < rc`), and numbers are lower than other identifiers (`1 < alpha`).
* When all identifiers are equal, the longer list is higher: `alpha < alpha.1`.
* Build metadata is ignored: `1.2.3+a` and `1.2.3+b` have the same precedence.

Full example: `1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-alpha.beta < 1.0.0-beta < 1.0.0-beta.2 < 1.0.0-beta.11 < 1.0.0-rc.1 < 1.0.0`.


Ranges
======

Ranges work like [npm's](https://github.com/npm/node-semver#ranges).

| Range                 | Means                                                  |
|-----------------------|--------------------------------------------------------|
| `1.2.3`, `=1.2.3`     | Exactly 1.2.3 (build metadata ignored)                 |
| `>1.2.3`, `>=1.2.3`   | Higher than; higher than or equal to                   |
| `<1.2.3`, `<=1.2.3`   | Lower than; lower than or equal to                     |
| `^1.2.3`              | `>=1.2.3 <2.0.0`: no change to the first non-zero part |
| `^0.2.3`              | `>=0.2.3 <0.3.0`                                       |
| `^0.0.3`              | `>=0.0.3 <0.0.4`                                       |
| `^1.2`, `^1.2.x`      | `>=1.2.0 <2.0.0`                                       |
| `^0.0`, `^0.0.x`      | `>=0.0.0 <0.1.0`                                       |
| `^1`, `^0`            | `>=1.0.0 <2.0.0`, `>=0.0.0 <1.0.0`                     |
| `~1.2.3`              | `>=1.2.3 <1.3.0`: patch changes only                   |
| `~1.2`, `~1`          | `>=1.2.0 <1.3.0`, `>=1.0.0 <2.0.0`                     |
| `1.2.x`, `1.2.*`, `1.2` | `>=1.2.0 <1.3.0`                                     |
| `1.x`, `1.*`, `1`     | `>=1.0.0 <2.0.0`                                       |
| `*`, `x`, `X`, empty  | Any version                                            |
| `>1.2`, `>1`          | `>=1.3.0`, `>=2.0.0`                                   |
| `<=1.2`, `<=1`        | `<1.3.0`, `<2.0.0`                                     |
| `>=1.2`, `<1.2`       | `>=1.2.0`, `<1.2.0`                                    |
| `1.2.3 - 2.3.4`       | `>=1.2.3 <=2.3.4`: both ends included                  |
| `1.2 - 2`             | `>=1.2.0 <3.0.0`: a partial end covers its whole range |
| `A B`                 | Both A and B (items separated by spaces)               |
| `A \|\| B`            | A or B                                                 |

Spaces after an operator are allowed (`>= 1.2.3`). Wildcards can only follow numbers (`1.x` is valid, `x.1` and `1.x.3` are not), and a prerelease needs a full version (`1.2.3-beta`, not `1.2-beta`). Numbers in ranges can be at most 9007199254740991, like npm. In a hyphen range, the `-` needs a space on each side and neither end can have an operator. `~>` and npm's "loose" mode are not supported and are reported as invalid.


Prereleases in ranges
---------------------

As in npm, a version with a prerelease, such as `1.2.3-beta.2`, only matches a range when one of its items, on the same side of `||`, has a prerelease on the same major, minor and patch (`1.2.3`). Someone who asks for `^1.2.0` wants stable versions, not every prerelease up to 2.0.0.

| Version        | Range                   | Matches | Why                                             |
|----------------|-------------------------|---------|-------------------------------------------------|
| `1.2.3-beta`   | `>1.2.3-alpha`          | Yes     | The range has a prerelease of 1.2.3             |
| `1.2.4-beta`   | `>1.2.3-alpha`          | No      | No prerelease of 1.2.4 in the range             |
| `1.2.3-beta`   | `>=1.0.0`, `*`, `1.2.x` | No      | No prereleases in the range                     |
| `1.2.4-beta`   | `^1.2.3 \|\| >=1.2.4-0` | Yes     | The second side has a prerelease of 1.2.4       |


API
===

Invalid input (a version, range or variable name) makes a function return 2 and print a message on stderr, such as `semver: invalid version: 1.2`, except for `semver::isValid`, which only answers yes or no.


`semver::compare()`
-------------------

Compares two versions and sets a variable to `-1` (the first is lower), `0` (same precedence) or `1` (the first is higher). The variable name must be a plain name (letters, digits and `_`, not starting with a digit); the variable is set with `printf -v`, so no code can run through it.

* `$1` - Name of the variable to set.
* `$2` - Version A.
* `$3` - Version B.

Returns 0 on success, 2 when a version or the variable name is not valid (the variable is then not changed).

    semver::compare result 1.2.3 1.10.0
    echo "$result"  # -1

    semver::compare result 1.0.0 1.0.0-rc.1
    echo "$result"  # 1

    semver::compare result v1.2.3 1.2.3+build
    echo "$result"  # 0


`semver::isValid()`
-------------------

Checks whether a string is a valid Semantic Versioning 2.0.0 version. A leading `v` is allowed.

* `$1` - Version to check.

Returns 0 when valid, 1 otherwise.

    semver::isValid 1.2.3-beta.1+build.5  # Valid
    semver::isValid v1.2.3                # Valid
    semver::isValid 1.2                   # Not valid
    semver::isValid 01.2.3                # Not valid


`semver::satisfies()`
---------------------

Checks whether a version is in a range. See [Ranges](#ranges).

* `$1` - Version.
* `$2` - Range. Missing or empty means any version.

Returns 0 when the version is in the range, 1 when it is not, 2 when the version or the range is not valid. Every side of `||` is checked, so an invalid range is reported even when an earlier side matched.

    semver::satisfies 1.4.2 '^1.2.0'            # Yes
    semver::satisfies 2.0.0 '>=1.0.0 <2.0.0'    # No
    semver::satisfies 0.3.0 '^0.2.0 || ^0.3.0'  # Yes
    semver::satisfies 0.3.0 '^0.2.0'            # No
    semver::satisfies 1.2.3-rc.1 '^1.2.3-rc.0'  # Yes
    semver::satisfies 1.2.3 '1.2.3 - 2.0.0'     # Invalid range: returns 2


License
=======

This project is placed under an [MIT License](LICENSE.md).
