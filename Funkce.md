# Funkce
Funkce je blok kódu, který můžeme pojmenovat a později zavolat. Díky tomu můžeme část kódu, který funkce obsahuje, snadno opakovaně využít v našem programu, aniž bychom museli celý kód znovu přepisovat. Funkce nám také umožňují kód lépe organizovat a efektivněji upravovat.

Například. Pokud budu chtít v rámci programu převádět hodnotu z kilometrů na míle, nemusím pokaždé vypisovat vzoreček, místo toho můžu vytvořit funkci a zavolat jí.

Do funkcí mohu psát jakýkoliv kód, takže například podmínky, cykly. atd.

### Vytvoření funkce

Funkci vytvoříme pomocí slovíčka funcation, poté zvolíme její název, pak použijeme kulaté závorky (funkce může, ale nemusí přijímat tzv. parametry) a poté složené závorky, které ohraničují blok kódu dané funkce

![image](https://user-images.githubusercontent.com/84028625/230990922-f5341ba5-c7c2-4bbe-9a86-70afefa5d3f0.png)


### Zavolání funkce

Funkci mohu zavolat (spustit) tím, že napíšu její název a zadám parametr (ne každá funkce má parametr, pokud jej nemá, musím stejně napsat prázdné závorky)

![image](https://user-images.githubusercontent.com/84028625/230991071-27f3d019-3cfc-4d03-808e-66c31ef84593.png)


Po zavolání funkce se provede kód, tzn. do konzole se vypíše 

![image](https://user-images.githubusercontent.com/84028625/230991136-03d4f76c-15a3-46e4-8a2d-18d08605f3cc.png)




_Funkce se spouští až při jejím zavolání, dokud funcki nezavolám, je kód uvnitř funkce **neaktivní**_



## Parametry

### Funkce s parametry

Funkce může přijímat parametry, které píšu do závorky, když funkci vytvářím. Parametrů může mít i vícero.

![image](https://user-images.githubusercontent.com/84028625/230984720-e8e0d65d-4e32-499f-91c0-7b3178717f41.png)


Hodnoty, se kterými bude dané funkce konkrétně pracovat poté dosadím, když funkci zavolám. 

Například ![image](https://user-images.githubusercontent.com/84028625/230987740-3360aa16-fe6a-4478-9376-cf14d47f86b5.png) vypíše výsledek 
![image](https://user-images.githubusercontent.com/84028625/230987808-4cd773ea-c0f5-4d1d-aac6-fe8604ca56d8.png)



_Parametry fungují v rámci funkce v podstatě jako proměnné._
_V kódu funkce mohu vytvářet také klasické proměnné, ale pozor na to, pokud je definuji uvnitř funkce, tak s nimi nelze pracovat mimo danou funkci._



### Funkce bez parametrů

Ne každá funkce musí mít parametr. Pokud parametr nemá, vytvářím 

![image](https://user-images.githubusercontent.com/84028625/230987489-74548ae0-9166-470e-9e1c-f220444bd53c.png)

a volám funkci

![image](https://user-images.githubusercontent.com/84028625/230987244-5b08243f-784a-4448-b9f2-51d745ac9d9c.png)

s prázdnými kulatými závorkami. Tato funkce nepřijímá žádný parametr a proto bude mít statický kód, což ale může být často žádoucí.

![image](https://user-images.githubusercontent.com/84028625/230987561-e8cfaddf-4f29-43f7-b0d4-74b3d6dc4dfe.png)

## Return

Funkce nám také mohou vrátit nějakou hodnotu. K tomu používáme slovíčko **return**. Return **ukončí ** funkci a vrátí hodnotu tam, kde byla funkce zavolána. 
Tzn. jakýkoliv kód, který je ve funkci napsán po return se již neprovede.

![image](https://user-images.githubusercontent.com/84028625/230990022-5d0daab8-86ae-47ed-8978-d6404e5abd03.png)

Díky tomu mohu získat výsledek operace ve funkci a použít jej dále ve svém kódu. Takový výsledek mohu například schovat pod proměnnou

![image](https://user-images.githubusercontent.com/84028625/230990603-f2219493-b4a8-4d1b-900a-a9b49f884fa6.png)

Pod touto proměnnou je nyní schován výsledek funkce, tzn. číslo 8

## Anonymní funkce

Můžeme vytvářet také anonymní funkce, kterým nedáme název. Anonymní funkce jsou častokrát na jedno použití. Příklad u event listeneru:

![image](https://user-images.githubusercontent.com/84028625/230989123-3608c8a1-8819-46d2-bbf4-f5ea3aaa4cd1.png)

Anonymni funkci mohu také schovat do proměnné, ale většinou bývá v takovém případě lepší funkci rovnou pojmenovat.
