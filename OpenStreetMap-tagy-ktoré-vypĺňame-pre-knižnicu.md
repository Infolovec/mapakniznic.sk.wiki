Tagy nájdete v editore iD naľavo (All tags):

<img width="500" alt="screen shot 2016-10-12 at 16 03 04" src="https://cloud.githubusercontent.com/assets/225506/19313379/833c244e-9096-11e6-80a3-c544f8d2eb5c.png">

Povinné tagy:
* tag: [`amenity`](https://wiki.openstreetmap.org/wiki/Key:amenity) 
 * pre knižnice, letné čitárne a biblioboxy hodnota: [`library`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dlibrary)
 * pre knižné búdky hodnota: [`public_bookcase`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dpublic_bookcase)
* tag: [`name`](https://wiki.openstreetmap.org/wiki/Key:name), hodnota: názov knižnice,  napr. `Slovenská národná knižnica`
* tag: [`addr:city`](https://wiki.openstreetmap.org/wiki/Key:addr), hodnota: mesto/obec v ktorej sa knižnica nachádza, napr. `Martin`

Povinné pre knižnice, nepovinné pre knižné búdky a biblioboxy:
* tag: [`addr:street`](https://wiki.openstreetmap.org/wiki/Key:addr), hodnota: názov ulice, napr. `Námestie J.C.Hronského`
* tag: [`addr:streetnumber`](https://wiki.openstreetmap.org/wiki/Key:addr), hodnota: orientačné číslo domu, napr. `5`
* tag: [`addr:housenumber`](https://wiki.openstreetmap.org/wiki/Key:addr), hodnota: súpisné a orientačné číslo domu, napr. `2200/5`
 * ak nie je známe súpisné číslo, použijeme rovnakú hodnotu ako v `addr:streetnumber`

Nepovinné, ale dobré uviesť:
* tag: [`opening_hours`](https://wiki.openstreetmap.org/wiki/Key:opening_hours), hodnota: otváracie hodiny knižnice podľa [tohto formátu](https://wiki.openstreetmap.org/wiki/Key:opening%20hours?uselang=en-US#Values)
 * napríklad: `Mo 08:00-14:45; Tu-Fr 9:00-19:30; Sa 08:00-14:45`
 * Ak chcete zadať, že knižnica je v konkrétny deň zatvorená, na koniec aktuálnych otváracích hodín, napr `Mo-Th 09:00-19:00; Fr 12:30-16:00`, pridajte dátum kedy má byť zatvorené takýmto spôsobom: `Mo-Th 09:00-19:00; Fr 12:30-16:00; Oct 18 off`
* tag: [`addr:postcode`](https://wiki.openstreetmap.org/wiki/Key:addr), hodnota: PSČ
* tag: [`website`](https://wiki.openstreetmap.org/wiki/Key:website), hodnota: URL adresa stránka knižnice
* tag: [`contact:email`](https://wiki.openstreetmap.org/wiki/Key:contact), hodnota: emailová adresa knižnice
* tag: [`contact:facebook`](https://wiki.openstreetmap.org/wiki/Key:contact:facebook), hodnota: URL adresa facebook stránky knižnice
* tag: [`contact:google_plus`](https://wiki.openstreetmap.org/wiki/Key:contact:google_plus), hodnota: URL adresa Google+ stránky knižnice
* tag: [`contact:twitter`](https://wiki.openstreetmap.org/wiki/Key:contact:twitter), hodnota: URL adresa Twitter stránky knižnice
* tag: [`wheelchair`](https://wiki.openstreetmap.org/wiki/Key:wheelchair)
* tag: [`internet_access`](https://wiki.openstreetmap.org/wiki/Key:internet_access)

Iné:
* typ knižnice v OpenStreetMap nevypĺňame, pretože nemá taký tag. Túto informáciu si držíme [v zozname na mapakniznic.sk](https://github.com/Infolovec/mapakniznic.sk/blob/master/data/libraries.txt)