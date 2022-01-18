# Verkefni 1

## 1. Viðnám

`Notaðu mæli og mældu viðnám sem þú átt og merktu þau.`

![100K ohm](https://github.com/rbwldrf/VESM1_22/blob/b243d146ce29bc73781b3a027440339576c4188c/IMG_20220106_100218.jpg)

Mælir sýnir viðnám upp á 100K Ω (ohm).

`Lestu úr litahringjunum á viðnáminu, færðu sömu tölu?`

Brúnn jafngildir einum, svartur jafngildir núlli, og appelsínugulur jafngildir þremur, eða tíu í þriðja veldi í þeim stað sem það er, sem þýðir að viðnámið er merkt upp á 100K Ω (ohm).

![Litahringir viðnáms](https://github.com/rbwldrf/VESM1_22/blob/11ed5b11248d194f5157a974f9e97fd438805ea3/Screenshot_20220111-010924.jpg)

Viðnámið er merkt upp á 100K Ω (ohm).

## 2. Raðtengd lokuð rás

`Fáðu rauða LED peru til að loga á brauðbretti með einu 220 ohm viðnámi og 5V aflgjafa (Arduino) raðtengdri lokaðri rás.`

![LED pera í 5v afli yfir Arduino við 220 Ω viðnám](https://github.com/rbwldrf/VESM1_22/blob/f1e258944b5bdc424724017279cc330ace191364/IMG_20220111_021508.jpg)

`Prófaðu að skipta út viðnáminu í rásinni fyrir eitthvað annað, er einhver munur á birtunni?`

![LED pera í 5v afli yfir Arduino við 1K Ω viðnám](https://github.com/rbwldrf/VESM1_22/blob/121a76a8b56deed3e3639582bd4c0763af24d282/IMG_20220111_021825.jpg)

Birtan í perunni lækkar þegar notað er hærra viðnám.

## 3. LED Datasheet

`Hversu björt getur LED orðið (mcd)?`

Undir venjulegum kringumstæðum nær þetta LED ljós allt að 250 millicandelum.

`Hver eru hitaþolmörk LED?`

Hitamörk þessa LED-ljóss er uþb. 85°C.

## 4. Spenna, Forward Voltage og KVL lögmálið.

`Með Arduino sem aflgjafa, 220 ohm viðnám og rauða LED peru. Ef Forward Voltage á rauðri LED (mv. 20mA straum.) er 1.8V hvert er spennufallið hjá viðnáminu?`

(220 Ω * 20mA / 1000) = 4.4V

4.4V + 1.8V = 6.2V

Spennufall í viðnámi er 6.2V.

`Notaðu mælir og mældu spennufallið yfir LED og viðnámi, stemmir það útfrá KVL?`

(4.6V * 1000 - 220 Ω * 9.4mA) / 1000 = ~2.73V.

![spennufall í LED peru](https://github.com/rbwldrf/VESM1_22/blob/6375da498672b241d21f096414a2a897ba3b4457/IMG_20220118_123608.jpg)

## 5. Raðtengd LEDs

`Raðtengdu tvær rauðar LEDs með einu 220 ohm viðnámi og Arduino sem spennugjafa.`

![raðtenging](https://github.com/rbwldrf/VESM1_22/blob/b9a1ecfeb49318731f2b9703058102675fc92be8/IMG_20220118_132018.jpg)

## 9. Ohm's lögmálið í raðtengdri rafrás með viðnámi og LED.

`Reiknaðu út strauminn í raðtengdri rás með V=5V, R=220K og rautt LED.`

I = V / R

5v / 220k = 0.0227 = uþb. 220 Ω (ohm).


## 10. Takki og LED

`Settu upp rás með push switch button sem kveikir á LED peru.`

[![push switch](http://img.youtube.com/vi/FIvfDCOYRWo/0.jpg)](https://youtu.be/FIvfDCOYRWo "push switch")

