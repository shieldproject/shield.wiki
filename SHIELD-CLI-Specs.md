This page is intended to be used as an initial guide for developing CLI-based SHIELD acceptance tests.

##Global Functionality

#### Help

- `shield -h`, `shield --help`, and `shield help` should return the usage dialog for shield, listing globally applicable flags, as well as all the valid subcommands with their descriptions.
- `shield help <subcommand>` should return a description of the subcommand, along with usage + subcommand-specific flags

#### Version

- `shield -v` and `shield --version` should return the current version of the shield cli executable.
- `shield -H <shield API> status` should report the name and current version of the targeted shield API.

#### Debugging

- `shield -D` and `shield --debug` should enable CLI debugging
- `shield -T` and `shield --trace` should enable CLI trace-mode

#### Environment Variables

- The `SHIELD_API` environment variable should obviate the need for the `-H <shield API>` flag. If both are specified, the command-line flag should take precedence
- The `SHIELD_TRACE` environment variable should enable trace-mode when set to anything other than `0` `false` or `no`
- The `SHIELD_DEBUG` enviroment variable should enable debugging when set to anything other than `0` `false` or `no`

## Sub-commands

#### Schedules

#### Policies

#### Targets

#### Stores

#### Archives

#### Tasks

#### Jobs

#### Backing up + Restoring