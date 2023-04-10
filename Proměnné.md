# Proměnné (variables) v Javascriptu

Proměnné se snažíme nazývat co nejvíce popisně - její název co nejlépe popisoval, jakou hodnotu obsahuje

V Javascriptu se používá tzv. camelCase - když má proměnná dvě slova, první píšeme malým písmenkem, každé další velkým: prikladTakovePromenne

Nikdy nepoužívat diakritiku v názvech proměnných


## Tři způsoby vytváření (definování) proměnných


### let

![image](https://user-images.githubusercontent.com/84028625/224450891-800e3d9b-c7f4-4742-9c0b-c21163fe8693.png)

lze později přepsat
- při přepisování proměnné už nepoužíváme slovíčko let (to používáme pouze při prvotním definování proměnné)

![image](https://user-images.githubusercontent.com/84028625/225433383-16aaff7a-6b92-4155-bc6a-48550a7a88f6.png)



### const
nelze přepsat

![image](https://user-images.githubusercontent.com/84028625/224450905-27308daf-686a-4817-a905-8e12825345f6.png)


### var 
zastaralé, ale je dobré znát, může se objevit při googlení v cizím kódu

funguje podobně jako let

![image](https://user-images.githubusercontent.com/84028625/224450934-eb0b73e8-9589-4e2a-86d8-3b67d7f4a7cd.png)



## Typy proměnných

### string
(text) psán vždy v uvozovkách

![image](https://user-images.githubusercontent.com/84028625/224451007-eed47305-0e4d-4620-a8dc-49d5115a605c.png)


### int 
(celé číslo) psáno bez uvozovek

![image](https://user-images.githubusercontent.com/84028625/224451022-85ee06c8-f5fc-49a3-86a9-17ada25efff1.png)


### float / double
(desetinné číslo)

![image](https://user-images.githubusercontent.com/84028625/224451113-33f3aa92-54c0-4609-b753-c1fe06a627aa.png)

### boolean
(true nebo false)

![image](https://user-images.githubusercontent.com/84028625/224451292-702ec144-9e2a-46cc-8414-d98041d04982.png)



### array 
(seznam) psát do hranatých závorek, hodnoty oddělené čárkou

![image](https://user-images.githubusercontent.com/84028625/224451419-8a94c5fa-ccc0-47a6-8bcf-d58cc2ce44c3.png)


### object 
(bude probíráno v pozdější látce)


## Práce s proměnnými

Na základě toho, o jaký typ proměnné se jedná s nimi mohu rozdílně pracovat.

### Spojování proměnných

Pokud máme string (text), mohu proměnné spojovat (concatenate) pomocí znaménka +

![image](https://user-images.githubusercontent.com/84028625/230992583-6a0509ca-b7b5-4864-b8ff-239c27ae099e.png)

Vypíše:

![image](https://user-images.githubusercontent.com/84028625/230992678-36ac6373-7d3c-4f5e-9f09-15bda443e38a.png)


Text mohu spojovat i s dalším textem a tím do něj přidat například mezery a čárky, nebo jakýkoliv další text.

![image](https://user-images.githubusercontent.com/84028625/230992499-ed2e0dff-d04b-473d-923f-d2751bb6b209.png)

![image](https://user-images.githubusercontent.com/84028625/230992518-4817fa5c-1931-4ebf-b4b5-b7b00d8a17f1.png)


### Matematické operace

Pokud mám číslo, tedy integer nebo float (desetinné číslo), mohu pomocí + provádět sčítání.

![image](https://user-images.githubusercontent.com/84028625/230992919-0e51efb7-5bd2-4248-a2e0-04811c055110.png)


![image](https://user-images.githubusercontent.com/84028625/230992953-1a9f87b7-8740-4b4c-9047-4164bf677aca.png)



Stejným způsobem mohu použít další matematické operace: - (odčítání), * (násobení), / (dělení) nebo například ** (na x-tou) 


**Modulo**

% tzn. modulo, dá nám zbytek dvou čísel po dělení

4%2 bude 0. (4/2 = 2 a zbytek 0)

7%2 bude 1. (7/2 = 3 a zbytek 1)

(modulo pracuje s celými čísly, takže např. 3%2 je také 1)
