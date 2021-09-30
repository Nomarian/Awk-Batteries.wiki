# Before reading

If you don't know awk, Please read the manpage before reading.
* [gawk manual](https://www.gnu.org/software/gawk/manual/html_node/Splitting-By-Content.html#Splitting-By-Content)

### Vocabulary
 * **RS** Record Separator (this is usually newline, awk uses an abstract name because we can change this to whatever we want)
 * **FS** Field Separator
 (This is what you usually see as $0, $1, $2), A field is what a line is usually split into, look at the manual for more information


***

# CSV


## tl;dr

put [csv.awk](https://github.com/Nomarian/Awk-Batteries/blob/master/Units/ucsv.awk) in your $AWKPATH and just `awk -f $AWKPATH/csv.awk -e '{your script}'`

Put `export AWKPATH=$HOME/Langs/Awk:/usr/share/awk` in your ~/.profile

Nearly everything spits out csv, but if you can, try to convert your file to another format (tsv), csv is great (can embed any character), but it also requires parsing (making it slow)

if your fields don't need newlines or tabs, convert to tsv.


***

[gawk has a chapter of it in its manual](https://www.gnu.org/software/gawk/manual/html_node/Splitting-By-Content.html#Splitting-By-Content)

Parsing csv's are particularly tricky, yes, the format seems simple at first and perfectly suitable for awk


### Simple Format

```
one, two, three
```

Awk parser


```
 BEGIN {FS=OFS=","}
```

Simple right? Now what happens if you want a field with a comma? well, you're gonna need to write a parser


### Commas in fields (The less simple format)


the RFC states that you should enclose a comma in a string, like so:


```
 "one,",two,"three"
```


If you read the gawk chapter on splitting fields, you would know about FPAT but what if you want to keep things portable instead? portable awk does not have FPAT, so you will need to split the fields manually.


_For an up to date version, look at the file instead_
[Units/csv/split.awk](https://github.com/Nomarian/Awk-Batteries/blob/master/Units/csv/split.awk)


```
# ---------- Units/csv/split.awk
# Will Split a csv file into NF fields
# Call check.awk before this so you get multi-line records

BEGIN { FS="\037";OFS="," }

{
 csvrecord = csvrecord $0
 $0="" # I think this erases NF but it differs between awks

 # Can't split(/","/) so this if is a workaround
 if ( csvrecord ~ /^([^",]*|"([^",]|"")*")*$|^(([^",]*|"([^",]|"")*")*,([^",]*|"([^",]|"")*")*)+$/ ) {
	NF = split(csvrecord,csvfields,/,/) # This works if theres no ","
	for ( i=1;i<=NF;i++ ) $i = csvfields[i]
  } else {
   while( match(csvrecord,/^([^",]|"([^"]|"")*")*,/) ){ # This is basically a lua string.gmatch
	$(++NF)		= substr(csvrecord,RSTART,RLENGTH-1)
	csvrecord	= substr(csvrecord,RSTART+RLENGTH)
   }
	$(++NF) = csvrecord
 }
 csvrecord = ""
}
```


to use this in portable awk, the best thing is to put it an $AWKPATH, and use as so `awk -f $AWKPATH/csvsplit.awk -f <({print NR ":" NF ":" "MY SCRIPT HERE"})` or in gawk as gawk -f $AWKPATH/csvsplit.awk -e '{print NR ":" NF}' yourfile.csv


### Newlines in fields


Although the script works, rfc of csv states that a field can also contain a newline, Trying to make RS into a regex is,  a bad idea. and portable awk does not contain gawk's RT and sure you can probably sponge the entire file and keep it in memory, but what if its a big file? bigger than your memory?


Its better to stream, and keep RS as is


```
# ---------- Units/csv/check.awk
# Will check to see if its a multiline record

# Multi-Line String
(!csvrecord && /"/ && !/^([^"]|"[^"]*")*$/) || (csvrecord && /^([^"]|"[^"]*")*$/) {
 csvrecord = csvrecord $0 ORS; NR--; next
}


END {
 divider = "---------------------------"

 if (csvrecord) {
	printf("Unterminated record\t%i\n%sRecord:\n%s\n\n",NR,divider,csvrecord) > "/dev/stderr"
	exit 1
 }
}
```

* [e36freaks csv module](https://github.com/e36freak/awk-libs/blob/master/csv.awk)
* [My csv unit for streaming](https://github.com/Nomarian/Awk-Batteries/blob/master/Units/csv.awk)


***


# TSV


Before you start using csv, you should know or try tsv


## Advantages
 * faster to parse
 * Easy to read and edit
## Disadvantages/NOTE
 * can't have a newline in a field
 * can't have a tab in a field


tsv is exactly what you would expect csv to be but without the hassle of parsing


### Awk parser


```
 BEGIN {FS=OFS="\t"}
```