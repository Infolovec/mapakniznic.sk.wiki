Tagy nájdete v editore iD na tomto mieste:

<img width="500 alt="screen shot 2016-10-12 at 16 03 04" src="https://cloud.githubusercontent.com/assets/225506/19313061/72cc727c-9095-11e6-84b0-ad69432996c2.png">

Povinné tagy:
* tag: [`amenity`](https://wiki.openstreetmap.org/wiki/Key:amenity) 
 * pre knižnice a letné čitárne hodnota: [`library`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dlibrary)
 * pre knižné búdky hodnota: [`public_bookcase`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dpublic_bookcase)
* tag: [`name`](https://wiki.openstreetmap.org/wiki/Key:name), hodnota: názov knižnice,  napr. `Slovenská národná knižnica`
* tag: [`addr:city`](https://wiki.openstreetmap.org/wiki/Key:addr), hodnota: mesto/obec v ktorej sa knižnica nachádza, napr. `Martin`

Povinné pre knižnice, nepovinné pre knižné búdky a biblioboxy:
* tag: [`addr:street`](https://wiki.openstreetmap.org/wiki/Key:addr), hodnota: názov ulice, napr. `Námestie J.C.Hronského`
* tag: [`addr:housenumber`](https://wiki.openstreetmap.org/wiki/Key:addr), hodnota: orientačné číslo domu, napr. `5`
* tag: [`addr:streetnumber`](https://wiki.openstreetmap.org/wiki/Key:addr), hodnota: súpisné a orientačné číslo domu, napr. `5/30`
 * ak nie je známe súpisné číslo, použijeme rovnakú hodnotu ako v `addr:housenumber`

Nepovinné, ale dobré uviesť:
* tag: [`opening_hours`](https://wiki.openstreetmap.org/wiki/Key:opening_hours), hodnota: otváracie hodiny knižnice podľa [tohto formátu](https://wiki.openstreetmap.org/wiki/Key:opening%20hours?uselang=en-US#Values)
 * napríklad: `Mo 08:00-14:45; Tu-Fr 9:00-19:30; Sa 08:00-14:45`
* tag: [`addr:postcode`](https://wiki.openstreetmap.org/wiki/Key:addr), hodnota: PSČ
* tag: [`website`](https://wiki.openstreetmap.org/wiki/Key:website), hodnota: URL adresa stránka knižnice
* tag: [`contact:email`](https://wiki.openstreetmap.org/wiki/Key:contact), hodnota: emailová adresa knižnice
* tag: [`contact:facebook`](https://wiki.openstreetmap.org/wiki/Key:contact:facebook), hodnota: URL adresa facebook stránky knižnice
* tag: [`contact:google_plus`](https://wiki.openstreetmap.org/wiki/Key:contact:google_plus), hodnota: URL adresa Google+ stránky knižnice
* tag: [`contact:twitter`](https://wiki.openstreetmap.org/wiki/Key:contact:twitter), hodnota: URL adresa Twitter stránky knižnice


### Ako zadať, že knižnica je v konkrétny deň zatvorená

Tento postup použite ak chcete nastaviť, že knižnica bude zatvorená napr. 18.10. kvôli inventúre.

Postupujte podľa návodu [Ako zmeniť údaje o existujúcej knižnici](https://github.com/Infolovec/mapakniznic.sk/wiki/Ako-prida%C5%A5-alebo-zmeni%C5%A5-%C3%BAdaje-o-kni%C5%BEnici#ako-zmeni%C5%A5-%C3%BAdaje-o-existuj%C3%BAcej-kni%C5%BEnici), a v kroku 4. nájdite v ľavej časti sekciu "Hours":

<img width="600" alt="04b" src="https://cloud.githubusercontent.com/assets/225506/18125297/ee256c8a-6f75-11e6-9522-88a704ee4c3e.png">

Na koniec aktuálnych otváracích hodín, napr `Mo-Th 09:00-19:00; Fr 12:30-16:00`, pridajte dátum kedy má byť zatvorené, takýmto spôsobom:

```
Mo-Th 09:00-19:00; Fr 12:30-16:00; Oct 18 off
```