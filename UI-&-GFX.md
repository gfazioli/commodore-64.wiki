# COLORED LIST

Press `CTRL + ?`

```basic
100 PRINT "HELLO"
110 REM "{COLOR}
120 PRINT "HELLO"
```

# QUOTE INPUT

![Quote Input](images/quote-input.png)

```basic
100 POKE 198,1:POKE 631,34
110 INPUT A$
```

# VERTICAL LINE

![Vertical line](images/vertical-line.png)

```basic
100 FOR R =1 TO 24:POKE 55296+33+40*R,5:POKE 1024+30+40*R,71:NEXT R
```

# CURSOR BLINKING

```basic
POKE 788,55 : REM OR POKE 788,60 OR 78 OR 77 OR 71 OR 72 OR 73
```
