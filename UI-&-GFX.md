# Colored List

Press `CTRL + ?`

```basic
100 PRINT "HELLO"
110 REM "{COLOR}
120 PRINT "HELLO"
```

# Quote Input

![Quote Input](images/quote-input.png)

```basic
100 POKE 198,1:POKE 631,34
110 INPUT A$
```

# Vertical line

![Vertical line](images/vertical-line.png)

```basic
100 FOR R =1 TO 24:POKE 55296+33+40*R,5:POKE 1024+30+40*R,71:NEXT R
```
