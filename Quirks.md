## setting RS to "" doesn't actually mean anything

Suppose we want to absorb all the input to memory.

a simple RS="" should work right? not quite, lets try mimicking a /tmp/$nl$nl file

`seq 3 | awk 'BEGIN {printf "/tmp/" }{print ""}' | awk 'BEGIN{FS=OFS=RS=ORS=""} {printf("%s\n",$0)}'`


The solution is to instead set RS to something for it to absorb all the input 0x00 is probably the best solution


`seq 3 | awk 'BEGIN {printf "/tmp/" }{print ""}' | awk 'BEGIN{FS=OFS=RS=ORS="\x00"} {printf("%s",$0)}'`



## Array evaluation differences


std0out from irc noted this difference between awk implementations you should be aware of.

```
nawk 'BEGIN{ i = 1; A[i++] = i++; for(j in A) print(j, A[j], i); }'
2 1 3

gawk 'BEGIN{ i = 1; A[i++] = i++; for(j in A) print(j, A[j], i); }'
2 1 3

mawk 'BEGIN{ i = 1; A[i++] = i++; for(j in A) print(j, A[j], i); }'
1 2 3
```

This is probably because A[i++] = i++, differs between awk implementations.

To explain what is happening and reading from left to right, you would expect that _a[i++] = i++_ would set a[1] = 2, leaving i to be 3.

The catch is that gawk evaluates from right to left. so it actually becomes a[2] = 1 leaving i to be 3.


## Assignments with short circuit evaluation.

Sometimes you may want to abuse short circuit evaluation and do an assignment depending on an operation. lets take a practical example

```
awk 'BEGIN{1 && y=2 && y=4;print y}'
1
```

This would set y to 1, this is because to awk, your expression is actually

`1 && y= (2 && y=4)`

instead use

```
awk 'BEGIN{1 && (y=2) && y=4;print y}'
4
```

## No conversions to ascii characters

if you want to evaluate a hex string to convert it to a character it is not possible.



## Testing with (element in array) instead of array[element]


Testing the existence of an element using array[element] actually creates it


Consider this piece of code


```
echo foo bar baz | awk '{split($0,a); delete a[1]} # continued further down
```

With this interchangeable code

```
 {for(i=1;i<=length(a);i++) { print i; if (a[i]) printf("a[%i] = %s\n",i,a[i]) }}'
```

```
 {l=length(a); for(i=1;i<=l;i++) { print i; if (a[i]) printf("a[%i] = %s\n",i,a[i]) }}'
```

You'd expect both of them to behave the same, however, they will not.


## Portable BEGINFILE

Gawk offers the handy BEGINFILE and ENDFILE pattern

Although a BEGINFILE can be mimicked in portable awk, ENDFILE cannot.

If you want to mimic BEGINFILE, use

```
FNR==NR {lastfilename=FILENAME}
lastfilename!=FILENAME {
 # Your code here
 lastfilename=FILENAME
}
```

By keeping note of the last FILENAME switch, we can mimic a BEGINFILE, do note that you can also semi mimic an ENDFILE in the BEGINFILE above, however you will need to also handle the last file in the END pattern, for more information look at Commands/wc.awk


## Mimicking input from awk

By default awk will read from stdin, but what if you want to read from a specific file in a directory?

Well, you should use change ARGV and also increase ARGC, the best method is below

```
BEGIN{ARGV[ARGC++]="/a/file"}
```