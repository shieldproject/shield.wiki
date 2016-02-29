This page is intended to be used as an initial guide for developing CLI-based SHIELD acceptance tests.

##Global Functionality

#### Help

- `shield -h`, `shield --help`, and `shield help` should return the usage dialog for shield, listing globally applicable flags, as well as all the valid subcommands with their descriptions. Should exit non-zero.
- `shield help <subcommand>` should return a description of the subcommand, along with usage + subcommand-specific flags. Should exit non-zero

#### Version

- `shield -v` and `shield --version` should return the current version of the shield cli executable. Should exit 0
- `shield -H <shield API> status` should report the name and current version of the targeted shield API. Should exit 0

#### Debugging

- `shield -D` and `shield --debug` should enable CLI debugging
- `shield -T` and `shield --trace` should enable CLI trace-mode

#### Environment Variables

- The `SHIELD_API` environment variable should obviate the need for the `-H <shield API>` flag. If both are specified, the command-line flag should take precedence
- The `SHIELD_TRACE` environment variable should enable trace-mode when set to anything other than `0` `false` or `no`
- The `SHIELD_DEBUG` enviroment variable should enable debugging when set to anything other than `0` `false` or `no`

## Sub-commands

#### Schedules
- `shield list schedules` and `shield schedules`
  - Happy Path:
<table>
<tr><th><b>Summary</b></th><td>Prints a list of defined schedules</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>
Name           Summary          Frequency / Interval (UTC)
====           =======          ==========================
Daily Backups  my daily backups daily 3am
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td></td></tr>
<tr><th><b>Return Code</b></th><td>0</td></tr>
</table>
    - Failure to connect to shield:
<table>
<tr><th><b>Summary</b></th><td>Prints an error message</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td><pre>Could not connect to http//my.shield.ip:8080/ - Connection timed out</pre></td></tr>
<tr><th><b>Return Code</b></th><td>2</td></tr>
</table>
    - No schedules defined in shielddb:
<table>
<tr><th><b>Summary</b></th><td>Prints an error message</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>No schedules have been defined
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td></td></tr>
<tr><th><b>Return Code</b></th><td>0</td></tr>
</table>

- `shield show schedule`
    - Multiple schedules defined in shielddb:
<table>
<tr><th><b>Summary</b></th><td>Prints list of schedules, prompts user to pick one, then prints related schedule details</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>$ shield show schedule
More than one backup schedule matched your search for '':

      Name           Summary          Frequency / Interval (UTC)
      ====           =======          ==========================
   1) Daily Backups                   daily 3am
   2) hourly         Runs every hour  hourly at :22


  Which backup schedule do you want? [1-2] 1


Name:     Daily Backups
Summary:
Timespec: daily 3am
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td></td></tr>
<tr><th><b>Return Code</b></th><td>0</td></tr>
</table>
    - One schedule defined in shielddb:
<table>
<tr><th><b>Summary</b></th><td>Prints schedule details for the only schedule</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>$ shield show schedule
$ shield show schedule
Name:     Daily Backups
Summary:
Timespec: daily 3am
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td></td></tr>
<tr><th><b>Return Code</b></th><td>0</td></tr>
</table>
    - Failure to connect to shield:
<table>
<tr><th><b>Summary</b></th><td>Prints an error message</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td><pre>Could not connect to http//my.shield.ip:8080/ - Connection timed out</pre></td></tr>
<tr><th><b>Return Code</b></th><td>2</td></tr>
</table>
    - No schedules defined in shielddb:
<table>
<tr><th><b>Summary</b></th><td>Prints an error message</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>No schedules have been defined
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td></td></tr>
<tr><th><b>Return Code</b></th><td>0</td></tr>
</table>

- `shield show schedule <schedule_name>`
     - Multiple schedules match `<schedule_name>`:
<table>
<tr><th><b>Summary</b></th><td>Prints list of matching schedules, prompts user for selection, shows schedule details about the chosen schedule</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>$ shield show schedule y
More than one backup schedule matched your search for 'y':

      Name           Summary          Frequency / Interval (UTC)
      ====           =======          ==========================
   1) Daily Backups                   daily 3am
   2) hourly         Runs every hour  hourly at :22


  Which backup schedule do you want? [1-2] 2


Name:     hourly
Summary:  Runs every hour
Timespec: hourly at :22
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td></td></tr>
<tr><th><b>Return Code</b></th><td>0</td></tr>
</table>

     - Only one schedule matches `<schedule_name>`:
<table>
<tr><th><b>Summary</b></th><td>Prints schedule details for the requested schedule</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>$ shield show schedule
$ shield show schedule daily
Name:     Daily Backups
Summary:
Timespec: daily 3am
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td></td></tr>
<tr><th><b>Return Code</b></th><td>0</td></tr>
</table>
    - Failure to connect to shield:
<table>
<tr><th><b>Summary</b></th><td>Prints an error message</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td><pre>Could not connect to http//my.shield.ip:8080/ - Connection timed out</pre></td></tr>
<tr><th><b>Return Code</b></th><td>2</td></tr>
</table>
    - No schedules match `schedule_name`:
<table>
<tr><th><b>Summary</b></th><td>Prints an error message</td></tr>
<tr><th><b>Example stdout</b></th><td><pre>No schedules matching `nonexistent-schedul` have been defined
</pre</td></tr>
<tr><th><b>Example stderr</b></th><td></td></tr>
<tr><th><b>Return Code</b></th><td>0</td></tr>
</table>
#### Policies

#### Targets

#### Stores

#### Archives

#### Tasks

#### Jobs

#### Backing up + Restoring