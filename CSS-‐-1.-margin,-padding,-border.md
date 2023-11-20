# Margin, padding, border... border-box

![image](https://github.com/JS-Trebesin/Gympl-21/assets/84028625/74cff6d4-dc2e-4d6a-a997-68e4ced63f35)

## Margin

Margin je prostor mezi prvek a dalším(i) prvek(y). Jak daleko jsou od sebe, jaký je mezi nimi odstup.

Když nastavíme prvku margin, bude stydlivý, začne si od ostatních držet odstup.

Margin můžeme nastavit pro každou stranu zvlášť:

```css
.nahodny_prvek {
    margin-top: 10px;
    margin-right: 10px;
    margin-bottom: 10px;
    margin-left: 10px;
}
```

nebo najednou

```css
.nahodny_prvek {
    margin: 10px;
    /* 10 px pro margin všemi směry */
}
```

popř. pokud máme rozdílné hodnoty tak můžeme nastavit:

```css
.nahodny_prvek {
    margin: 10px 15px 20px 25px;
    /* v pořadí top right bottom left - aneb od shora po směru hodin. ručiček*/
}
```

nebo se často používají dvě hodnoty

```css
.nahodny_prvek {
    margin: 10px 20px;
    /* 10px pro top a bottom, 20px pro right a left*/
}
```

## Padding

Padding je vycpávka, vnitřní prostor mezi obsahem a borderem.

Pro padding platí stejné, co pro margin, také padding můžeme nastavit pro každou stranu zvlášť.

```css
.nahodny_prvek {
    padding: 10px;
    /* 10 px pro padding všemi směry */
}
```

popř. pokud máme rozdílné hodnoty tak můžeme nastavit:

```css
.nahodny_prvek {
    padding: 10px 15px 20px 25px;
    /* v pořadí top right bottom left - aneb od shora po směru hodin. ručiček*/
}
```

nebo se často používají dvě hodnoty

```css
.nahodny_prvek {
    padding: 10px 20px;
    /* 10px pro top a bottom, 20px pro right a left*/
}
```

## Border

Border je okraj prvku.
Nejdůležitější hodnoty borderu jsou:

-   `border-width` -> tloušťka borderu
-   `border-style` -> jeho styl, např. plná čára nebo přerušovaná
-   `border-color` -> jeho barva

Tyto hodnoty můžeme napsat zvlášť

```css
.nahodny_prvek {
    border-width: 2px;
    border-style: solid;
    border-color: black;
}
```

nebo zkráceně

```css
.nahodny_prvek {
    border: 2px solid black;
}
```

## Border-box

Pokud mám u prvku nastavenou šířku, např. 200px, border 5px a padding 20px, celková šířka prvku bude 200+5+20 = 225. 

```css
.nahodny_prvek {
    width: 200px;
    border: 5px solid black;
    padding: 20px;
    /* celková šířka prvku = 225px */
}
```

Border-box nám usnadňuje práci. Nastaví prvek tak, aby se jeho celková šířka řídila hodnotou nastavenou u `width`, tedy 200px, a to bude jeho celková šířka včetně paddingu a borderu.

```css
.nahodny_prvek {
    box-sizing: border-box;
    width: 200px;
    border: 5px solid black;
    padding: 20px;
    /* celková šířka prvku = 200px */
}
```

To samé platí pro výšku. Toto nám usnadní práci, pokud na šířce prvku závisí postavení ostatních prvků na mé stránce. Pokud se v budoucnu rozhodnu změnit border nebo padding, nerozhodí mi to rozvržení mé webové stránky. Z toho důvodu se velmi často nastavuje `box-sizing: border-box` pro všechny prvky na stránce (* znamená nastav to pro vše).

```css
* {
    box-sizing: border-box;
}
```

