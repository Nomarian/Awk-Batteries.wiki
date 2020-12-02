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

This would set y to 1, this is because y is setting (maybe?) to true, which is what the && is returning

instead use


```
awk 'BEGIN{1 && (y=2) && y=4;print y}'
4
```

## No conversions to ascii characters

if you want to evaluate a hex string to convert it to a character it is not possible.