
# Cron

The software utility __cron__ is a time-based job scheduler in Unix-like operating systems. It is a daemon that executes scheduled commands. Cron is started automatically from `/etc/init.d` on entering multi-user runlevels. People who set up and maintain software environments use cron to schedule jobs (commands or shell scripts) to run periodically at fixed times, dates, or intervals.

Cron is driven by a __crontab__ (cron table) file, a configuration file that specifies shell commands to run periodically on a given schedule. Users can have their own individual crontab files and often there is a system-wide crontab file (usually in `/etc` or a subdirectory of `/etc`) that only system administrators can edit.

## Cron Expression

Traditional cron format :

```
<Minute> <Hour> <Day_of_the_Month> <Month_of_the_Year> <Day_of_the_Week>
```

What it consist of :

```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of the month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of the week (0 - 6) (Sunday to Saturday: 7 is also Sunday on some systems)
│ │ │ │ │
│ │ │ │ │
│ │ │ │ │
* * * * * command to execute
```

Enhanced version of cron format, which has an additional (6th) field: <Year> :

```
<Minute> <Hour> <Day_of_the_Month> <Month_of_the_Year> <Day_of_the_Week> <Year>
```

What it consist of :

```
+----------------- minute (0 - 59)
│ +--------------- hour (0 - 23)
│ │ +------------- day of the month (1 - 31)
│ │ │ +----------- month (1 - 12)
│ │ │ │ +--------- day of the week (0 - 6) (Sunday to Saturday: 7 is also Sunday on some systems)
│ │ │ │ │ +------- Year (1900 - 3000)
│ │ │ │ │ |
│ │ │ │ │ |
* * * * * * command to execute
```

The syntax of each line expects a cron expression made of five fields, followed by a shell command to execute.

| Field        | Required | Allowed values  | Allowed special characters | Remarks
|--------------|----------|-----------------|----------------------------|--------------
| Minutes      | Yes      | 0–59            | `*` `,` `-`                |
| Hours        | Yes      | 0–23            | `*` `,` `-`                |
| Day of month | Yes      | 1–31            | `*` `,` `-` `?` `L` `W`    | `?` `L` `W` only in some implementations
| Month        | Yes      | 1–12 or JAN–DEC | `*` `,` `-`                |
| Day of week  | Yes      | 0–6 or SUN–SAT  | `*` `,` `-` `?` `L` `#`    | `?` `L` `W` only in some implementations
| Year         | No       | 1970–2099       | `*` `,` `-`                | This field is not supported in standard/default implementations

The month and weekday abbreviations are not case-sensitive.

In the particular case of the system crontab file (`/etc/crontab`), a user field inserts itself before the command. It is generally set to `root`.

- Comma (`,`) : Commas are used to separate items of a list. For example, using "MON,WED,FRI" in the 5th field (day of week) means Mondays, Wednesdays and Fridays.
- Hyphen (`-`) : Hyphens define ranges. For example, 2000–2010 indicates every year between 2000 and 2010, inclusive.
- Percent (`%`) : Percent-signs (`%`) in the command, unless escaped with backslash (`\`), are changed into newline characters, and all data after the first % are sent to the command as standard input.

While normally the job is executed when the time/date specification fields all match the current time and date, there is one exception: if both "day of month" (field 3) and "day of week" (field 5) are restricted (not "*"), then one or both must match the current day.

For example, the following clears the Apache error log at one minute past midnight (00:01) every day, assuming that the default shell for the cron user is Bourne shell compliant:

```
1 0 * * * printf "" > /var/log/apache/error_log
```

This example runs a shell program called export_dump.sh at 23:45 (11:45 PM) every Saturday.

```
45 23 * * 6 /home/oracle/scripts/export_dump.sh
```

The configuration file for a user can be edited by calling crontab -e regardless of where the actual implementation stores this file.

## Examples

- `* * * * * *` : Each minute
- `59 23 31 12 5 *` : One minute  before the end of year if the last day of the year is Friday
- `59 23 31 DEC Fri *` : Same as above (different notation)
- `45 17 7 6 * *` : Every  year, on June 7th at 17:45
- `45 17 7 6 * 2001,2002` : Once a   year, on June 7th at 17:45, if the year is 2001 or  2002
- `0,15,30,45 0,6,12,18 1,15,31 * 1-5 *` : At 00:00, 00:15, 00:30, 00:45, 06:00, 06:15, 06:30, 06:45, 12:00, 12:15, 12:30, 12:45, 18:00, 18:15, 18:30, 18:45, on 1st, 15th or 31st of each  month, but not on weekends
- `*/15 */6 1,15,31 * 1-5 *` : Same as above (different notation)
- `0 12 * * 1-5 * (0 12 * * Mon-Fri *)` : At midday on weekdays
- `* * * 1,3,5,7,9,11 * *` : Each minute in January,  March,  May, July, September, and November
- `1,2,3,5,20-25,30-35,59 23 31 12 * *` : On the  last day of year, at 23:01, 23:02, 23:03, 23:05, 23:20, 23:21, 23:22, 23:23, 23:24, 23:25, 23:30, 23:31, 23:32, 23:33, 23:34, 23:35, 23:59
- `0 9 1-7 * 1 *` : First Monday of each month, at 9 a.m.
- `0 0 1 * * *` : At midnight, on the first day of each month
- `* 0-11 * * *` : Each minute before midday
- `* * * 1,2,3 * *` : Each minute in January, February or March
- `* * * Jan,Feb,Mar * *` : Same as above (different notation)
- `0 0 * * * *` : Daily at midnight
- `0 0 * * 3 *` : Each Wednesday at midnight
- `* * * * * /sbin/ping -c 1 192.168.0.1 > /dev/null` : executes the `ping` command every minute of every hour of every day of every month. The standard output is redirected to dev null so we will get no e-mail but will allow the standard error to be sent as a e-mail.
- `* * * * * /sbin/ping -c 1 192.168.0.1 > /dev/null 2>&1` : Same as above and no e-mail ever.

## Configuration files

Cron reads `/etc/crontab`, which is in a slightly different format. Additionally, cron reads the files in `/etc/cron.d`.

CentOS initial `/etc/crontab` file example :

```
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root

# For details see man 4 crontabs

# Example of job definition:
# .------------ minute (0 - 59)
# | .---------- hour (0 - 23)
# | | .-------- day of month (1 - 31)
# | | | .------ month (1 - 12) OR jan,feb,mar,apr ...
# | | | | .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# | | | | |
# * * * * * user-name command to be executed
```

## Cron permissions

These two files play an important role:

- `/etc/cron.allow` : If this file exists, it must contain your username for you to use cron jobs.
- `/etc/cron.deny` : If the cron.allow file does not exist but the /etc/cron.deny file does exist then, to use cron jobs, you must not be listed in the /etc/cron.deny file.

Note that if neither of these files exists then, depending on site-dependent configuration parameters, either only the super user can use cron jobs, or all users can use cron jobs.

# References

- https://en.wikipedia.org/wiki/Cron
- http://www.nncron.ru/help/EN/working/cron-format.htm
- https://www.pantz.org/software/cron/croninfo.html
