Tento návod je určený pre tých ktorý chcú dosiahnuť niečo nasledovné:

<img width="500" alt="screen shot 2016-09-28 at 17 38 34" src="https://cloud.githubusercontent.com/assets/225506/18920673/6957aa0c-85a2-11e6-9c0a-7c5326bc0a6a.png">

Túto funkcionalitu využíva napríklad [knižnica ÚĽUV](http://kniznicauluv.sk/index.php?option=com_content&view=article&id=252&Itemid=101) alebo [CREPČ](http://cms.crepc.sk/kontakty.aspx).

### Postup:

#### Krok 1. 

Na mapakniznic.sk si zvoľte knižnicu a skopírujte jej URL adresu, napríklad:

```
https://mapakniznic.sk/n4350948595#miestna-kniznica-vajnory
```

#### Krok 2.

Do URL adresy vložte výraz `embed` nasledovným spôsobom:

```
https://mapakniznic.sk/embed/n4350948595#miestna-kniznica-vajnory
```

#### Krok 3. 

Takto upravenú URL adresu použite v iframe elemente v HTML kóde vašej webstránky:

```html
<iframe src="https://mapakniznic.sk/embed/n4350948595#miestna-kniznica-vajnory" 
        height="350" 
        width="400">
</iframe>
```

Výšku a šírku iframe-u si prispôsobte dizajnu vašej webstránky.

***


Screenshot ktorý je hore na tejto stránke ma nasledovný HTML kód:

```html
<html>
  <body>
    <h1>Toto je moja webstránka</h1>
    <p>Do ktorej je vložená mapa knižníc tak, že ukazuje na konkrétnu knižnicu</p>
   
    <iframe src="https://mapakniznic.sk/embed/n4350948595#miestna-kniznica-vajnory" 
          height="350" 
          width="400" 
          style="border: 0">
    </iframe>
  </body>
</html>
```