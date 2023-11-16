Welcome to the FIX wiki!

Command to execute FIX Message Parser

```awk
awk -f FIXtest.awk fix.log
```

Command to execute FIX Message Parser if SOH is message seperator
```
awk -F"\001" -f FIXtest.awk fix.log
```
Reference: https://stackoverflow.com/questions/2602538/split-a-line-of-text-in-bash-using-soh-delimiter