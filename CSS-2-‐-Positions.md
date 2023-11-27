# Position

`position` je CSS vlastnost, která nám umožňuje hýbat prvky na stránce.

V CSS můžeme nastavit tyto pozice:

-   static
-   relative
-   absolute
-   fixed
-   sticky

## static

Position static je základní (defaultní) nastavení všech prvků v CSS. Pokud má prvek `position: static` znamená to, že s ním nemůžeme hýbat

## relative

`position: relative` nám umožňuje měnit pozici daného prvku a nastavit mu hodnoty:

-   top
-   bottom
-   right
-   left

```css
.jednicka {
    position: relative;
    top: 30px;
    left: 50px;
}

/*  prvek bude 30px od shora a 50px zleva od své původní pozice */
```

<img src="https://github.com/JS-Trebesin/Gympl-21/assets/84028625/ed3faa60-10b5-4a7b-89c3-390b6c5fe1a7" alt="drawing" style="width:100px;"/>



Pomocí `position: relative` říkáme, jak daleko bude prvek relativně od své původní pozice (na obrázku výše označeno bíle)

## absolute

`position: absolute` se ze všech pozic používá nejčastěji. Absolute "vytrhne" prvek z dokumentu a způsobí, že ostatní prvky okolo něj jej začnou ignorovat. Opět můžeme nastavit hodnoty:

-   top
-   bottom
-   right
-   left

```css
.nadrazeny-div {
    position: relative;
}

.jednicka {
    position: absolute;
    top: 30px;
    left: 50px;
}
```

Pomocí `position: absolute` říkáme, kde se bude nacházet v poměru ke svému nejbližšímu nadřazenému prvku s `position` jinou, než je `static`.

Tzn. nadřazenému prvku (parentu) musíme nastavit `position: relative`, která bez dalšího nastavení směru sama o sobě nezpůsobí další změnu, ale umožní, že v našem případě prvek s classou `.jednicka` bude 30px zhora a 50px zleva od svého parenta.

Pokud by měl parent `position: static` (což má defaultně), `top` a `left` u `.jednicka` by se počítalo od celého `body`.


<img src="https://github.com/JS-Trebesin/Gympl-21/assets/84028625/8b3b81e7-4fe3-4182-81da-01a983167eb6" alt="drawing" style="width:400px;"/>

Ostatní prvky začali jedničku ignorovat a dvojka se tedy posunula na její původní místo.

## fixed

`position: fixed` fixně "přilepí" prvek k dokumentu a prvek se nepohne, ani pokud dokumentem scrollujeme. Nastavení směru (top, right, bottom, left) u fixed vždy platí ve vztahu k celému body.

```css
.jednicka {
    position: fixed;
    top: 30px;
    left: 50px;
}
```


<img src="https://github.com/JS-Trebesin/Gympl-21/assets/84028625/8ca77a52-f871-4425-9212-209902ae2b80" alt="drawing" style="width:400px;"/>

## sticky

`position: sticky` se chová jako `relative` do té doby, dokud nescrollujeme níže a poté se "přichytí" ke stránce a začne se chovat jako `fixed`.

```css
.jednicka {
    position: sticky;
    top: 30px;
    left: 50px;
}
```


<img src="https://github.com/JS-Trebesin/Gympl-21/assets/84028625/9f2d0643-03b9-4214-850a-f9d278f6fddb" alt="drawing" style="width:400px;"/>

## Demo

Na [této stránce](https://js-trebesin.github.io/visualize-code/positions/positions.html) si můžete vyzkoušet chování divů v případě nastavení position static, relative a absolute.
