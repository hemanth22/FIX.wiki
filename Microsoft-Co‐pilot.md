```awk
BEGIN {
    FS = "|";
    print "Parsing FIX messages";
}

{
    for(i = 1; i <= NF; i++) {
        split($i, kv, "=");
        tag = kv[1];
        value = kv[2];
        
        # Process the tag and value based on the extracted FIX44.xml definitions
        print "Tag: " tag ", Value: " value;
    }
}

```