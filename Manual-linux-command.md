## Set an alias

```bash
alias t='tr '\''\01\02\03\04\05'\'' '\''|{}:;'\'''
```

## Execute the command to get logs

```bash
grep -ia BANZAI fix_logs.log | t
```