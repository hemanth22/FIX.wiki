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

## Alternative with alias

```
alias t="tr '\x01' '|'"
echo -e "8=FIX.4.2\x019=100\x0135=D\x01" | t
```