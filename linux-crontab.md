edit cron job :

```
> crontab -e
```

list current cron jobs :

```
> crontab -l
```

remove all cron jobs :

```
> crontab -r
```

crontab notation :

```
*             *           *         *           *
minutes(0-59) hours(0-23) day(1-31) month(1-12) week(0-7)
```

comments :

```
# comment #
#--------------------#
# this is comment. #
#--------------------#
```

example :

```
# Run every minutes
* * * * * /home/script/test.sh
# Run every friday 05:45
45 5 * * 5 /home/script/test.sh
# Run every 10 minutes interval
*/10 * * * * /home/script/test.sh > /dev/null 2>&1
# Run at between 01:00 and 01:30 everyday
0-30 1 * * * /home/script/test.sh >> /home/script/test.sh.log 2>&1
```

crontab backup :

```
> crontab -l > /home/bak/crontab_bak.txt
```

crontab log :

```
> tail -n 100 /var/log/cron
```
