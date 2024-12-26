Sed command to replace SOH Seperator to `|`
```
sed -i 's/\x01/|/g' input_fix_messages.txt
```