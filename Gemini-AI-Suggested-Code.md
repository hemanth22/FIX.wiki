
```awk
BEGIN {
  FS = "="
  OFS = "="
  while (getline < "FIX44.xml") {
    if ($1 ~ /<field/ && $2 ~ /name/) {
      sub(/<field name="/, "", $0)
      sub(/" type="/, "", $0)
      sub(/>/, "", $0)
      field_name[$1] = $2
    }
  }
}

{
  if ($1 in field_name) {
    $1 = field_name[$1]
  }
  print
}
```

```
awk -f fix_parser.awk your_fix_message.txt
```