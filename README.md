# ESE 123 Lab 9: Stopwatch & Timer

**Interactive page:** https://cad281.github.io/ese123-lab9/

All labs: [⌂ Home](https://cad281.github.io/ese123-fall2026/) · [Lecture notes](https://cad281.github.io/ese123-fall2026/lecture/) · [Lab 1: DC Power & Ohm's Law](https://cad281.github.io/ese123-lab1/) · [Lab 2: Digital Multimeter](https://cad281.github.io/ese123-lab2/) · [Lab 3: SPICE & Soldering](https://cad281.github.io/ese123-lab3/) · [Lab 4: Function Generator & Scope](https://cad281.github.io/ese123-lab4/) · [Lab 5: Capacitors & Scope](https://cad281.github.io/ese123-lab5/) · [Lab 6: Operational Amplifiers](https://cad281.github.io/ese123-lab6/) · [Lab 7: Assembly Language & Buzzer](https://cad281.github.io/ese123-lab7/) · [Lab 8: SOS in C](https://cad281.github.io/ese123-lab8/) · [Lab 9: Stopwatch & Timer](https://cad281.github.io/ese123-lab9/) · [Lab 10: Crystal & Clock](https://cad281.github.io/ese123-lab10/) · [Lab 11: ADC & USB Charger](https://cad281.github.io/ese123-lab11/) · [Lab 12: USB-C & Final Assembly](https://cad281.github.io/ese123-lab12/)

A TA-written guide for ESE 123 students: **what** you do in Pre-lab 9 and Lab 9, **why** it works, and **how** to do it step by step. The interactive page draws integer division as piles of dots, lets you press the board’s buttons and see the bit mask, shows the four-digit display in slow motion, and runs a working stopwatch and countdown timer.

Handouts: [Pre-lab 9 & Lab 9 PDFs](https://github.com/cad281/ese123-fall2026/tree/main/handouts/lab09)

---

## What this lab is about

| You will… | Using… |
|---|---|
| (Pre-lab) Integer `/` and `%`, `if`/`else`, bit masks for buttons | Pencil, any text editor |
| Solder the 4-digit LED display, Q1–Q4 (2N3906) and SW1–SW3 | Soldering iron |
| Display 6837 using `display_digit` from `functions.h` | MPLAB X |
| Turn a counter into a stopwatch (start/stop/reset, stops at 99.99) | Buttons UP/OK/DOWN |
| Turn the stopwatch into a 10/20/30 s countdown that buzzes once | Buzzer from Lab 7 |

## Why it matters

- `/` and `%` on integers split numbers **exactly**, with no rounding errors. That is how every digital display shows digits.
- **Bit masks** let you read one pin out of eight. You’ll use them in every embedded program.
- The display is **multiplexed**: one digit at a time, so fast your eye sees all four.
- A timer paced by code is never accurate. That motivates the crystal in Lab 10.

## How to do it, step by step

### Pre-lab

1. `75/54`-style questions: how many **whole** times does the divisor fit? `%` is what is left.
2. Odd test: `X % 2 == 1`. Even: `X % 2 == 0`. Use `if…else` for two different actions.
3. DOWN is **PE2** → mask `0b00000100`. `PORTE_IN & 0b00000100` is 0 when pressed.
4. Assignment `=` stores; comparison `==` tests.

### Build (steps 1–6)

1. Display: straighten pins, insert one at a time, flush. Solder one pin, check, solder the rest. Keep the film on.
2. Q1–Q4 (2N3906): flat side to outline. SW1 UP, SW2 OK, SW3 DOWN snap in.
3. Solder and trim.

### Display and counter (steps 7–15)

1. New project → new C source; new header **functions.h**, paste the Brightspace `functions.h` into it.
2. Build and program: the display shows **6837**.
3. Set `number = 0` and add `number++;` after the ones digit: it counts quickly; past 9999 it shows garbage.

### Stopwatch (steps 16–29)

1. Add the decimal point on digit 2 (≈100 counts/s).
2. `char run = 0;` and `if (run == 1) number++;`
3. UP: `if ((PORTE_IN & 0b00000001) == 0) run = 1;` OK stops (`run = 0`), DOWN resets (`number = 0`).
4. `if (number == 9999) run = 0;` right after the increment.
5. Refactor › Rename `number` → `hundredths`. TA check-off. Time 99.99 against your phone. Screenshot your code and save it for Lab 10.

### Countdown timer (steps 30–39)

1. New project; copy the header and stopwatch code.
2. Count down (`hundredths--`). UP/OK/DOWN load 1000/2000/3000 and start; stop at 0.
3. Buzzer function: a while loop toggling the buzzer pin with `_delay_ms(1)`; ~3 s. Call it **once** when the timer reaches 0 (nested if + `run = 0`).
4. TA check-off, screenshots, quiz.

## What you should observe and why

| You see… | Because… |
|---|---|
| All four digits look lit | Multiplexing faster than the eye can follow |
| Counting is ~25% too fast without the decimal point | Loop time sets the speed; the decimal point adds time |
| Garbage after 9999 | 10000/1000 = 10 is not one digit |
| Stopwatch drifts from your phone | Loop timing, not a real clock (fixed in Lab 10) |
| Display dark while buzzing | The chip runs the buzzer loop instead of the display |
| Buzzer keeps going off | Missing the `run = 0` (or nested if) when reaching 0 |

## Formula sheet

### Integer division

```
a / b  → whole part only (both ints)
```

**Use it when:** Splitting a count into tens, hundreds…; anywhere you want no fraction.

**Example:** 16/3 = 5, 17/3 = 5, 18/3 = 6.

### Modulo (remainder)

```
a % b  = a − b × (a / b)
```

**Use it when:** Finding what is left over, wrapping counters, odd/even tests.

**Example:** 17 % 3 = 2. X % 2 = 1 means X is odd.

### Digit extraction

```
d1 = n/1000
d2 = n%1000/100
d3 = n%100/10
d4 = n%10
```

**Use it when:** Showing a number 0–9999 on the four-digit display.

**Example:** 6837 → 6, 8, 3, 7.

### Button test with a mask

```
pressed ⇔ (PORTE_IN & (1<<n)) == 0
```

**Use it when:** Reading one button and ignoring the rest. UP = PE0, OK = PE1, DOWN = PE2.

- `UP`: 0b00000001
- `OK`: 0b00000010
- `DOWN`: 0b00000100

**Example:** PORTE_IN = 0b11111011 & 0b00000100 = 0 → DOWN pressed.

### Stopwatch counts

```
hundredths = seconds × 100
```

**Use it when:** Loading or checking stopwatch/timer values.

**Example:** 20 s → 2000; display 99.99 s = 9999.

### Loop-timed accuracy

```
error % = (real − shown)/shown × 100
```

**Use it when:** Comparing your stopwatch to a phone (step 27).

**Example:** Shows 99.99 s when the phone says 104.2 s → about 4.2% slow.


## Practice questions

**Q1.** Using integer division, what is 93 / 25?

<details><summary>Show answer</summary>

**3**. 25 fits into 93 three whole times (75); the fraction 0.72 is discarded.

</details>

**Q2.** What is 93 % 25?

<details><summary>Show answer</summary>

**18**. 93 − 3×25 = 18.

</details>

**Q3.** Write an if statement that adds 3 to a char Y when Y is even.

<details><summary>Show answer</summary>

**if (Y % 2 == 0) Y = Y + 3;**. Y % 2 is 0 for even numbers. Use == to compare, not =.

</details>

**Q4.** PORTE_IN reads 0b11111101. Which button is pressed?

<details><summary>Show answer</summary>

**OK (PE1)**. Bit 1 is the only 0 among bits 0–2; pressed buttons read 0.

</details>

**Q5.** What does PORTE_IN & 0b00000001 equal when UP is released and DOWN is pressed?

<details><summary>Show answer</summary>

**1 (0b00000001)**. The mask keeps only bit 0 (UP). UP released → bit 0 = 1. DOWN’s bit is masked away.

</details>

**Q6.** disp_int = 4096. What is displayed in digit 3 by display_digit(disp_int%100/10, 3)?

<details><summary>Show answer</summary>

**9**. 4096 % 100 = 96; 96 / 10 = 9.

</details>

**Q7.** A loop runs 125 times per second and adds 1 each time. How long until the display reads 99.99?

<details><summary>Show answer</summary>

**80 s**. 9999 counts / 125 per s ≈ 80 s, so it runs about 25% fast as a stopwatch.

</details>

**Q8.** Which value should the OK button load for a 45-second countdown?

<details><summary>Show answer</summary>

**4500**. The timer counts hundredths: 45 × 100.

</details>


## Report & quiz guide

- **Pre-lab:** show the working for `/` and `%`; write the if/else and masking code neatly.
- **Check-offs:** stopwatch (start/stop/reset/stop at 99.99) and timer (10/20/30 s, buzz once).
- **Quiz uploads:** commented code screenshots and your phone-vs-stopwatch timing.

<!--XQ-START-->
## Lecture notes & exam practice

Read first (from the [ESE 123 lecture notes](https://cad281.github.io/ese123-fall2026/lecture/)):

- [14. Analog vs digital & number systems](https://cad281.github.io/ese123-fall2026/lecture/#numbers): Analog signals are voltages proportional to something real. Digital signals use a few discrete levels, usually two (binary). Computers count…
- [17. Switches, bit masks, if statements & the multiplexed display](https://cad281.github.io/ese123-fall2026/lecture/#buttons): Buttons pull a pin to ground, so pressed = 0. To test one button you AND the port with a mask that has a 1 only at that bit. The 4-digit dis…

### Exam-style questions for Lab 9

**Q1** (Final review Q2). Bits are numbered 7 (MSB) to 0 (LSB). You want if (PORTD_IN & x) to detect if bit 6 is set and ignore everything else. What decimal value is x?

<details><summary>Answer</summary>

**64**. x = 1<<6 = 0b01000000 = 64.

</details>

**Q2** (Practice Q11). Same idea: if (PORTA_IN & x) should detect bit 4. Decimal x?

<details><summary>Answer</summary>

**16**. 1<<4 = 0b00010000 = 16.

</details>

**Q3** (Final review Q3). What is the decimal integer 55 % 0b00001010 in C?

<details><summary>Answer</summary>

**5**. 0b00001010 = 10. 55 % 10 = 5.

</details>

**Q4** (Final review Q6). What is the decimal integer 21 / 0x2 in C?

<details><summary>Answer</summary>

**10**. 0x2 = 2. Integer division truncates: 21/2 = 10.

</details>

**Q5** (Practice Q13). What is the integer 170 % 23 in C?

<details><summary>Answer</summary>

**9**. 23 × 7 = 161, 170 − 161 = 9.

</details>

**Q6** (Practice Q14). What is the integer 100 / 23 in C?

<details><summary>Answer</summary>

**4**. 23 × 4 = 92 ≤ 100 < 115. Integer division drops the remainder.

</details>

**Q7** (Final review Q19). What is 0x71 bitwise ANDed with 0xF? Answer in decimal.

<details><summary>Answer</summary>

**1**. 0111 0001 & 0000 1111 = 0000 0001 = 1. AND with 0xF keeps only the low nibble.

</details>

**Q8** (Final review Q18). What value is in b after this code runs?
```
int a = 5;
int b = 9;
for (int i = 1; i < a; i++)
{
    b = b + i;
}
```


<details><summary>Answer</summary>

**19**. i runs 1, 2, 3, 4 (stops before 5). b = 9 + 1 + 2 + 3 + 4 = 19.

</details>

**Q9** (Practice Q2). What value is in s after this runs? x is an int equal to 5.
```
int s = 0;
for (int i=1; i<x; i++)
{
    s += 1;
}
```


<details><summary>Answer</summary>

**4**. i = 1, 2, 3, 4 → four iterations.

</details>

**Q10** (Practice set Q6 · C code). What is in b after this runs? 
```
int a = 6;
int b = 1;
for (int i = 1; i < a; i++) { b = b + i; }

```


<details><summary>Answer</summary>

**16**. b = 1 + (1+2+3+4+5) = 16.

</details>

**Q11** (Practice set Q15 · C code). `j = 0; for (i = 0; i < m; i++) { j = j + k; }` with k = 11, m = 3. Value of j?

<details><summary>Answer</summary>

**33**. Loop runs 3 times: 3 × 11 = 33.

</details>

**Q12** (Practice set Q18 · C code). In C, j % k with j = 82, k = 13 (ints)?

<details><summary>Answer</summary>

**4**. 82 = 6 × 13 + 4.

</details>

**Q13** (Practice set Q16 · C code). What value of i makes j equal 7? 
```
j = 4;
if ((i  65))
    if ((i % 61) == 0) {
        PORTE_OUT = 0b00001000;
        j = 7;
        for (int k = 0; k < 100; k++) disp_float(i);
    }

```


<details><summary>Answer</summary>

**122**. Need a multiple of 61 between 65 and 180: 122.

</details>

**Q14** (Final review Q4). This code is used with your circuit: if (PORTE_IN & 0b00000001). What will cause the IF to execute its statement?UP pressedUP NOT pressedOK pressedOK NOT pressedDOWN pressedDOWN NOT pressed

<details><summary>Answer</summary>

**The UP button is NOT pressed**. Bit 0 of PORTE is UP (bit 1 is OK). Buttons are active-low: pressed pulls the pin to 0, released reads 1. The AND is true when bit 0 is 1 → not pressed.

</details>

**Q15** (Practice Q15). if (PORTE_IN & 0b00000010). This IF executes when which is true?UP pressedUP NOT pressedOK pressedOK NOT pressedDOWN pressedDOWN NOT pressed

<details><summary>Answer</summary>

**The OK button is NOT pressed**. Bit 1 = OK. Active-low again, so a 1 means released.

</details>

**Q16** (Practice set Q25 · Ports & LEDs). Which LED lights when you press DOWN? 
```
setup();
PORTC_DIR = 0b0011111;
PORTC_OUT = 0b1111110;
PORTA_DIR = 0b1111111;
while (1) {
    if ((PORTE_IN & 0b00000100) == 0) PORTA_OUT = 0b11111011;
    if ((PORTE_IN & 0b00000010) == 0) PORTA_OUT = 0b11111101;
    if ((PORTE_IN & 0b00000001) == 0) PORTA_OUT = 0b11111110;
}

```


<details><summary>Answer</summary>

**D5**. DOWN = PE2 (active-low). That sets PA2 = 0, which lights D5.

</details>

<!--XQ-END-->
