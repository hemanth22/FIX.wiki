Sed command to replace SOH Seperator to `|`
```
sed -i 's/\x01/|/g' input_fix_messages.txt
```

python code sample
```python
with open("input_fix_messages.txt","r") as f:
    for line in f:
        fields = line.split('\x01')
```