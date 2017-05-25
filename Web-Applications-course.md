This page is explicitly for my course at university.

Implementeeritud lahendusvõtted:
* 1.1.1. Andmete salvestamine andmebaasi: Näiteks [siin \(Database.java line 196\)](https://github.com/LittleEndu/suggestmemoe/blob/f644edf3a9f1f08972ad0b0a7379120abddbec5b/src/main/java/moe/suggestme/data/Database.java#L196) kutsub meetod [seda \(DAO.java line 125\)](https://github.com/LittleEndu/suggestmemoe/blob/f644edf3a9f1f08972ad0b0a7379120abddbec5b/src/main/java/moe/suggestme/data/DAO.java#L125)
* 1.1.2. Andmebaasi andmete esitamine (sh. JOIN lause): Näiteks [siin (Database.java ine 181)](https://github.com/LittleEndu/suggestmemoe/blob/f644edf3a9f1f08972ad0b0a7379120abddbec5b/src/main/java/moe/suggestme/data/Database.java#L181)
* 1.1.3. Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele: Terve lehekülg töötab ainult JavaScripti abil. Muudatusi tehakse näiteks [siin (moe.js line 38)](https://github.com/LittleEndu/suggestmemoe/blob/f644edf3a9f1f08972ad0b0a7379120abddbec5b/resources/public/moe.js#L38)
* 1.2.1. Andmete surumine: Server kasutab websocketit [siin \(PacketHandler.java line 52\)](https://github.com/LittleEndu/suggestmemoe/blob/f644edf3a9f1f08972ad0b0a7379120abddbec5b/src/main/java/moe/suggestme/server/PacketHandler.java#L52) ja client võtab selle vastu [siin \(moe.js line 16\)](https://github.com/LittleEndu/suggestmemoe/blob/f644edf3a9f1f08972ad0b0a7379120abddbec5b/resources/public/moe.js#L16).
* 1.2.4. AJAX kasutamine: Websocket töötab asünkroonselt. Kasutaja võib oma nimekirja muuta samal ajal aga server töötab soovituste saatmise kallal. Kui server on valmis soovitusi saatma toimub clienti poolt DOMi muutmine asünkroonselt.

Valideerimine:
* (X)HTML kehtivus: Validaator vigu ei leidnud.
* CSS kehtivus: Kõik 8 viga on seoses _unknown vendor selector_'itega
* Vastavus WCAG 2.0 standardile: Leitud valepositiivsed vead:
  * Visual lists may not be properly marked: Ennem ei olnud, nüüd on!
  * Unicode right-to-left marks or left-to-right marks may be required: Üle kirjutatud, kuigi ei tohiks tekitada ebasootsaid olukordi.
  * dir attribute may be required to identify changes in text direction: Tekst ei muuda oma suunda.
  * input element label, type of "text", is not positioned close to control: \<label> on sama \<div> sees kui \<input>
  * Text may refer to items by shape, size, or relative position alone: Igal elemendil on oma id. Elemendile viidatakse kasutades id'd.
  * input possibly using color alone: Saadav ka ilma värvita.
  * script may use color alone: Saadav ka ilma värvita.
  * 2.1 Keyboard Accessible: Make all functionality available from a keyboard: Kogu funktsionaalsus on saadav ka ainult klaviatuuriga (tab, shift+tab, enter, tähed)
  * 2.3 Seizures: Do not design content in a way that is known to cause seizures: Lehekülg ei muuda oma värve.
  * Document may be missing a "skip to content" link: Pole vaja. Kogu sisu on ilma selleta nähtav.
  * Groups of links with a related purpose are not marked: Kogu sisu on kogu aeg nähtav, seega kasutajal ei ole võimalik ära eksida.
  * title might not describe the document: Veebisaidi ainuke kasutatav leht.
  * Site missing site map: Veebisaidi ainuke kasutatav leht.
  * h1 may be used for formatting: Kunagi oli, enam mitte.
  * Words or phrases that are not in the document's primary language may not be identified: "anime"? on nimetus. 
  * Repeated components may not appear in the same relative order each time they appear: Tulevad küll, kui css töötab.
  * Long quotations may not be marked using the blockquote element: \<body> sees ei ole mitte ühtegi teksti...
  * label may not describe its associated control: Otsingu kasti \<label> on "Search". Rohkem \<input> elemente ei ole.
  * input element, type of "text", label may not describe the purpose or function of the control: Sama mis eelmine.
* Veebilehitsejate tugi: Pole võimalust ise kontrollida ☹️. Peaks olema 100% kui toetab JavaScripti.
* Aknasuuruste tugi: css on protsent põhine. Veebileht on kasutatav 320x480 korral ja ükskõik kui suures aknas.
* Heade praktikate järgimine: ❌ Ei ole saavutatud. Leht on funktsionaalne ainult JavaScriptiga ja koodi pole dokumenteeritud. Kõik ülejäänu on ok.