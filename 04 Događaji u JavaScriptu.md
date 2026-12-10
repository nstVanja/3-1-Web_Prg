# Događaji u JavaScriptu – materijal za učenike

Web programiranje · 3. razred · Dec 10, 2026 · @Vanja

## Šta su događaji

Događaj je svaka akcija ili promena na stranici na koju JavaScript može da reaguje: klik mišem, pomeranje miša, pritisak tastera, unos teksta u polje, učitavanje stranice.

Kod koji smo do sada pisali izvršavao se odmah, red po red. Kod koji obrađuje događaje čeka i izvršava se tek kada se događaj desi. Ovakav način pisanja programa zove se **programiranje vođeno događajima**.

Kod svakog događaja razlikujemo tri stvari:

- **Izvor događaja** – element na kom se događaj desio (dugme, slika, pasus, ceo prozor).
- **Tip događaja** – ime događaja, na primer `"click"` ili `"mouseover"`.
- **Metoda za obradu događaja** – funkcija koju pregledač poziva kada se događaj desi.

Primer iz života: zvono na vratima je izvor, pritisak na zvono je događaj, a zvonjava je reakcija (metoda za obradu događaja).

## Događaji u HTML tagovima

Najjednostavniji način da element reaguje na događaj je **atribut događaja** u samom HTML tagu. Ime atributa je ime događaja sa prefiksom „on”: `onclick`, `ondblclick`, `onmouseover`…

```html
<button onclick="alert('Zdravo!')">Klikni me</button>
```

Kada je kod duži od jedne naredbe, pišemo ga u funkciji unutar `<script>`, a u atributu samo pozivamo tu funkciju. Takva funkcija je metoda za obradu događaja.

```html
<button onclick="pozdrav()">Klikni me</button>
<p id="poruka"></p>

<script>
    function pozdrav() {
        document.getElementById("poruka").innerHTML = "Zdravo!";
    }
</script>
```

Jedan element može imati više atributa događaja, a ista funkcija može se pozvati iz više elemenata:

```html
<p onmouseover="istakni()" onmouseout="vrati()">Pređi mišem preko mene</p>
```

Funkciji se, kao pri svakom pozivu, mogu proslediti argumenti:

```html
<button onclick="promeni(1)">+1</button>
<button onclick="promeni(-1)">−1</button>
```

**Česte greške**

- U atributu pišemo poziv funkcije, sa zagradama: `onclick="pozdrav()"`. Bez zagrada, `onclick="pozdrav"`, funkcija se ne poziva.
- Atribut je pod dvostrukim navodnicima, pa tekst unutar njega pišemo pod jednostrukim: `onclick="alert('Zdravo!')"`.
- Ime funkcije u atributu mora biti napisano isto kao u `<script>`: `pozdrav` i `Pozdrav` nisu ista funkcija.
- Funkciju ne nazivajte kao ugrađene metode (`click`, `open`, `close`): iz atributa bi se pozvala metoda elementa ili dokumenta, a ne vaša funkcija.
- Ako klik ništa ne radi, otvorite konzolu (F12 → Console) i pročitajte grešku, na primer „pozdrav is not defined”.

## Parametri this i event

Iz atributa događaja funkciji možemo proslediti dve posebne vrednosti: `this`, element na kom je atribut napisan, i `event`, objekat sa podacima o događaju.

**this – element na kom se događaj desio**

```html
<button onclick="oboji(this)">Prvo dugme</button>
<button onclick="oboji(this)">Drugo dugme</button>

<script>
    function oboji(element) {
        element.style.backgroundColor = "yellow";
    }
</script>
```

Obojiće se samo dugme na koje je kliknuto. Zahvaljujući `this` ne moramo svakom elementu davati `id` i dohvatati ga sa `getElementById`.

**event – objekat događaja**

```html
<div onclick="gdeJeKlik(event)" style="width:300px; height:150px; border:1px solid gray;"></div>
<p id="rezultat"></p>

<script>
    function gdeJeKlik(e) {
        document.getElementById("rezultat").innerHTML = "Kliknuto na " + e.clientX + ", " + e.clientY;
    }
</script>
```

U atributu se piše tačno reč `event`; u funkciji parametar može imati bilo koje ime, najčešće `e`. Oba parametra mogu se proslediti zajedno: `onclick="obradi(this, event)"`.

| Svojstvo ili metoda | Šta znači |
| --- | --- |
| `e.type` | tip događaja, npr. `"click"` |
| `e.target` | element na kom se događaj desio (može biti i element unutar onog sa atributom) |
| `e.clientX`, `e.clientY` | položaj miša u pikselima, računat od gornjeg levog ugla prozora |
| `e.offsetX`, `e.offsetY` | položaj miša računat od gornjeg levog ugla samog elementa |
| `e.button` | koji taster miša je pritisnut: 0 levi, 1 srednji (točkić), 2 desni |
| `e.preventDefault()` | sprečava podrazumevano ponašanje pregledača, npr. otvaranje menija na desni klik |

## Najčešće korišćeni događaji

Događaje delimo u grupe prema tome šta ih izaziva: miš, tastatura, polja forme ili sama stranica. Ime događaja je ime atributa bez „on” (atribut `onclick` → događaj `click`). Događaje miša detaljno obrađujemo u nastavku.

| Grupa | Atribut | Kada se dešava |
| --- | --- | --- |
| Miš | `onclick` | klik levim tasterom miša |
| Miš | `ondblclick` | dvostruki klik |
| Miš | `onmouseover` / `onmouseout` | miš uđe na element / izađe sa elementa |
| Miš | `onmousemove` | miš se pomera preko elementa |
| Tastatura | `onkeydown` | taster je pritisnut |
| Tastatura | `onkeyup` | taster je otpušten |
| Forma | `oninput` | sadržaj polja se promeni (posle svakog unetog znaka) |
| Forma | `onchange` | vrednost polja je promenjena i potvrđena (npr. izbor u padajućoj listi) |
| Forma | `onfocus` / `onblur` | polje je dobilo / izgubilo fokus |
| Forma | `onsubmit` | forma se šalje |
| Stranica | `onload` (u tagu `<body>`) | stranica je učitana zajedno sa slikama |
| Stranica | `onresize` (u tagu `<body>`) | promenjena je veličina prozora |

## Događaji miša

Događaji miša su najkorišćeniji događaji na veb stranicama: njima pravimo dugmad, efekte pri prelasku mišem, igrice i crtanje.

| Atribut | Kada se dešava |
| --- | --- |
| `onclick` | taster miša je pritisnut i otpušten na istom elementu |
| `ondblclick` | dva brza klika na istom elementu |
| `onmousedown` | taster miša je pritisnut (još nije otpušten) |
| `onmouseup` | taster miša je otpušten |
| `onmouseover` | miš je ušao na element ili na neki element unutar njega |
| `onmouseout` | miš je izašao sa elementa ili sa nekog elementa unutar njega |
| `onmouseenter` | miš je ušao na element (samo jednom) |
| `onmouseleave` | miš je izašao sa elementa (samo jednom) |
| `onmousemove` | miš se pomera preko elementa (dešava se mnogo puta u sekundi) |
| `oncontextmenu` | desni klik, pre otvaranja menija pregledača |

**Redosled događaja pri kliku**

Jedan klik izaziva tri događaja, uvek ovim redom:

1. `mousedown` – taster je pritisnut
2. `mouseup` – taster je otpušten
3. `click` – klik je završen

Pri dvostrukom kliku pregledač prvo dva puta prijavi `click`, pa tek onda `dblclick`. Zato isti element obično ne treba da ima različite akcije u `onclick` i `ondblclick`.

**onmouseover ili onmouseenter?**

Oba događaja se dešavaju kada miš uđe na element. Razlika se vidi kada element ima elemente unutar sebe, na primer karticu sa naslovom i slikom:

- `onmouseover` i `onmouseout` se ponovo dešavaju svaki put kada miš pređe sa kartice na naslov ili sliku u njoj.
- `onmouseenter` i `onmouseleave` se dešavaju samo jednom: kada miš uđe u karticu i kada iz nje izađe.

Za efekte pri prelasku mišem (promena boje, okvira, senke) zato je sigurnije koristiti `onmouseenter` i `onmouseleave`.

## addEventListener – način koji se koristi u praksi

U realnim projektima događaji se najčešće ne pišu u HTML tagovima, već se dodaju iz JavaScript koda metodom `addEventListener`. Na ovom času radimo sa atributima, a ovde su samo osnove, da biste ovaj način prepoznali kada ga sretnete.

```html
<button id="dugme">Klikni me</button>

<script>
    let dugme = document.getElementById("dugme");
    dugme.addEventListener("click", function () {
        alert("Zdravo!");
    });
</script>
```

- Prvi parametar je ime događaja **bez** „on”: `"click"`, a ne `"onclick"`.
- Drugi parametar je funkcija koja se izvršava kada se događaj desi. Ime postojeće funkcije piše se bez zagrada: `dugme.addEventListener("click", pozdrav)`.
- `<script>` mora biti posle elementa (na kraju `<body>`), jer element mora da postoji kada mu dodajemo događaj.

|  | Atribut u tagu | addEventListener |
| --- | --- | --- |
| Gde se piše | u HTML tagu | u JavaScript kodu |
| Ime događaja | sa „on”: `onclick` | bez „on”: `"click"` |
| Više funkcija za isti događaj | ne | da |
| Uklanjanje događaja | ne | da, metodom `removeEventListener` |
| Upotreba | učenje, mali primeri | realni projekti |

U praksi se koristi zato što HTML ostaje čist, a sav JavaScript kod je na jednom mestu, često u posebnom `.js` fajlu.

## Primeri

Svih osam primera može se isprobati na stranici `dogadjaji-primeri.html`: levo je primer, desno njegov kod. HTML deo ide u `<body>`, a funkcije u `<script>`.

### Primer 1 – Brojač klikova

Koristi: `onclick`. Svaki klik na dugme povećava brojač i ispisuje novu vrednost.

```html
<button onclick="klik()">Klikni me</button>
<p id="brojKlikova">Broj klikova: 0</p>
```

```javascript
let broj = 0;

function klik() {
    broj++;
    document.getElementById("brojKlikova").innerHTML = "Broj klikova: " + broj;
}
```

Promenljiva `broj` je napisana van funkcije, pa pamti vrednost između dva klika. Da je napisana unutar funkcije, pri svakom kliku bi ponovo bila 0.

### Primer 2 – Dvostruki klik menja boju

Koristi: `ondblclick`, `this`. Dvostrukim klikom kvadrat naizmenično menja boju iz svetloplave u narandžastu i nazad.

```html
<div ondblclick="promeniBoju(this)" style="width:120px; height:120px; background-color:lightblue;"></div>
```

```javascript
function promeniBoju(element) {
    if (element.style.backgroundColor == "lightblue") {
        element.style.backgroundColor = "orange";
    } else {
        element.style.backgroundColor = "lightblue";
    }
}
```

Preko `this` funkcija dobija sam kvadrat, pa mu ne treba `id`. Jedan klik ne menja ništa, jer kvadrat ima samo atribut `ondblclick`.

### Primer 3 – Efekat pri prelasku mišem

Koristi: `onmouseover`, `onmouseout`. Kada miš pređe preko pasusa, tekst postaje beo na tamnoplavoj pozadini; kada miš ode, vraća se prvobitni izgled.

```html
<p onmouseover="istakni(this)" onmouseout="vrati(this)" style="padding:10px;">Pređi mišem preko mene</p>
```

```javascript
function istakni(element) {
    element.style.color = "white";
    element.style.backgroundColor = "darkblue";
}

function vrati(element) {
    element.style.color = "black";
    element.style.backgroundColor = "white";
}
```

Za jedan efekat potrebna su dva događaja: jedan postavlja novi izgled, drugi vraća stari.

### Primer 4 – Koordinate miša

Koristi: `onmousemove`, `event`. Dok se miš pomera preko table, ispod nje se ispisuje njegov položaj.

```html
<div onmousemove="pratiMis(event)" style="width:300px; height:200px; border:2px solid gray;"></div>
<p id="koordinate">X: 0, Y: 0</p>
```

```javascript
function pratiMis(e) {
    document.getElementById("koordinate").innerHTML = "X: " + e.clientX + ", Y: " + e.clientY;
}
```

Iz atributa prosleđujemo `event`, a u funkciji ga primamo kao parametar `e`. Koordinate `clientX` i `clientY` računaju se od gornjeg levog ugla prozora; sa `e.offsetX` i `e.offsetY` dobijamo položaj unutar same table.

### Primer 5 – Pritisak i otpuštanje tastera

Koristi: `onmousedown`, `onmouseup`. Ispisuje se koji je taster miša pritisnut na dugmetu, a zatim da je otpušten.

```html
<button onmousedown="pritisnut(event)" onmouseup="otpusten()">Pritisni i drži</button>
<p id="stanje">Taster nije pritisnut</p>
```

```javascript
let tasteri = ["levi", "srednji", "desni"];

function pritisnut(e) {
    document.getElementById("stanje").innerHTML = "Pritisnut je " + tasteri[e.button] + " taster";
}

function otpusten() {
    document.getElementById("stanje").innerHTML = "Taster je otpušten";
}
```

Svojstvo `e.button` daje broj tastera (0, 1 ili 2), koji koristimo kao indeks u nizu naziva.

### Primer 6 – Desni klik bez menija

Koristi: `oncontextmenu`, `this`, `event`. Desni klik na žutu zonu ne otvara meni pregledača, već ispisuje gde je kliknuto.

```html
<div oncontextmenu="desniKlik(this, event)" style="padding:20px; background-color:lightyellow;">Desni klik ovde</div>
```

```javascript
function desniKlik(element, e) {
    e.preventDefault();
    element.innerHTML = "Desni klik na poziciji " + e.clientX + ", " + e.clientY;
}
```

Metoda `e.preventDefault()` sprečava ono što bi pregledač inače uradio, u ovom slučaju otvaranje menija. Funkcija prima oba parametra: `this` i `event`.

### Primer 7 – onmouseover ili onmouseenter

Koristi: `onmouseover`, `onmouseenter`. Brojači pokazuju koliko puta se desio svaki od dva događaja dok mišem ulazimo u okvir i prelazimo preko pasusa u njemu.

```html
<div onmouseover="prebroj('over')" onmouseenter="prebroj('enter')" style="padding:20px; border:2px solid black;">
    Okvir
    <p style="background-color:lightgray;">Unutrašnji pasus</p>
</div>
<p id="brojaci">mouseover: 0 | mouseenter: 0</p>
```

```javascript
let brOver = 0;
let brEnter = 0;

function prebroj(vrsta) {
    if (vrsta == "over") {
        brOver++;
    } else {
        brEnter++;
    }
    document.getElementById("brojaci").innerHTML = "mouseover: " + brOver + " | mouseenter: " + brEnter;
}
```

Pri svakom prelasku sa okvira na pasus i nazad `mouseover` se ponovo dešava, a `mouseenter` samo pri ulasku u okvir. Ista funkcija poziva se iz dva atributa, sa različitim argumentom.

### Primer 8 – Jedna funkcija za više elemenata

Koristi: `onclick`, `this`. Klik na obojeni kvadrat boji naslov u boju tog kvadrata.

```html
<h2 id="naslov">Izaberi boju naslova</h2>
<div onclick="obojiNaslov(this)" style="display:inline-block; width:50px; height:50px; background-color:red;"></div>
<div onclick="obojiNaslov(this)" style="display:inline-block; width:50px; height:50px; background-color:green;"></div>
<div onclick="obojiNaslov(this)" style="display:inline-block; width:50px; height:50px; background-color:blue;"></div>
```

```javascript
function obojiNaslov(kvadrat) {
    document.getElementById("naslov").style.color = kvadrat.style.backgroundColor;
}
```

Sva tri kvadrata pozivaju istu funkciju. Preko `this` funkcija zna na koji je kvadrat kliknuto i iz njega čita boju.

## Zadaci za vežbu

Otvorite stranicu `dogadjaji-vezba.html` u editoru i u pregledaču. Svi elementi su već napravljeni i imaju `id`. Vi u tagove dodajete atribute događaja, a funkcije pišete u `<script>` na kraju fajla. Posle svake izmene sačuvajte fajl i osvežite stranicu (F5). Zadaci su poređani od lakših ka težim.

### Zadatak 1 – Sakrij i prikaži (osnovni)

Atributi: `onclick`. Elementi: dugme `btnSakrij`, pasus `tajna`.

Klik na dugme sakriva pasus ispod njega (`style.display = "none"`), a sledeći klik ga ponovo prikazuje. Tekst na dugmetu se menja: „Sakrij” kada je pasus vidljiv, „Prikaži” kada je sakriven.

### Zadatak 2 – Brojač sa tri dugmeta (osnovni)

Atributi: `onclick`. Elementi: dugmad `btnMinus`, `btnReset`, `btnPlus`, element `vrednost`.

Dugme „+1” povećava broj za 1, „−1” ga smanjuje za 1, a „Reset” ga vraća na 0. Broj se prikazuje u elementu `vrednost`. Kada je broj negativan, ispisuje se crvenom bojom, inače crnom. Savet: za „+1” i „−1” napišite jednu funkciju kojoj iz atributa prosleđujete 1 ili -1.

### Zadatak 3 – Semafor (osnovni)

Atributi: `onclick`, `this`. Element: krug `semafor`.

Svaki klik na krug menja njegovu boju redom: crvena → žuta → zelena → crvena… Boje čuvajte u nizu, a za prelazak sa poslednje na prvu boju upotrebite operator `%`.

### Zadatak 4 – Kartica (srednji)

Atributi: `onmouseenter`, `onmouseleave`. Elementi: `kartica`, pasus `poruka4`.

Kada miš uđe na karticu, ona dobija plavi okvir debljine 3px i svetloplavu pozadinu, a u pasusu `poruka4` piše „Miš je na kartici”. Kada miš izađe, kartica se vraća na prvobitni izgled (sivi okvir 1px, bela pozadina), a u poruci piše „Miš je napustio karticu”. Zašto ovde nije dobro koristiti `onmouseover` i `onmouseout`?

### Zadatak 5 – Veličina teksta (srednji)

Atributi: `ondblclick`, `oncontextmenu`. Element: pasus `tekst5`.

Dvostruki klik na pasus povećava veličinu slova za 2px, a desni klik je smanjuje za 2px, bez otvaranja menija pregledača. Početna veličina je 16px; slova ne smeju biti manja od 10px ni veća od 40px.

### Zadatak 6 – Gde je miš? (srednji)

Atributi: `onmousemove`, `onmouseleave`, `event`. Elementi: polje `polje6`, pasus `pozicija6`.

Dok se miš pomera preko polja širine 400px, u pasusu `pozicija6` ispisujte njegov položaj unutar polja (`e.offsetX`, `e.offsetY`) i reč „levo” ili „desno”, u zavisnosti od toga u kojoj je polovini polja. Kada miš napusti polje, ispišite „Miš nije u polju”.

### Zadatak 7 – Pritisni i drži (srednji)

Atributi: `onmousedown`, `onmouseup`, `onmouseleave`. Elementi: dugme `btnDrzi7`, pasus `poruka7`.

Dok je taster miša pritisnut na dugmetu, dugme ima tamnosivu pozadinu, beli tekst i natpis „Držiš me!”, a u pasusu `poruka7` piše koliko je puta dugme do sada pritisnuto. Kada se taster otpusti, dugme se vraća na prvobitni izgled. Isprobajte: pritisnite dugme, pa izvucite miš sa njega pre nego što otpustite taster. Šta se desi? Rešite problem atributom `onmouseleave`.

### Zadatak 8 – Paleta boja (srednji)

Atributi: `onclick`, `this`. Elementi: pet obojenih kvadrata, `platno8`, pasus `izabrana8`.

Klik na kvadrat boji pozadinu platna `platno8` u boju tog kvadrata, a u pasusu `izabrana8` ispisuje „Izabrana boja: ” i ime boje. Napišite samo jednu funkciju i pozovite je iz svih pet kvadrata.

### Zadatak 9 – Uhvati metu (izazov)

Atributi: `onclick`, `oncontextmenu`, `onmouseenter`, `onmouseleave`. Elementi: teren `teren9`, meta `meta9`, element `poeni9`.

U terenu (500 × 300px) nalazi se zelena meta (40 × 40px). Kada miš uđe na metu, ona postaje crvena, a kada izađe, ponovo zelena. Svaki klik na metu donosi poen (prikaz u `poeni9`) i premešta metu na nasumično mesto unutar terena: nove vrednosti za `style.left` i `style.top` dobijte pomoću `Math.random()`, tako da meta ne izađe iz terena. Desni klik na prazan deo terena (ne na metu) vraća poene na 0, bez otvaranja menija pregledača – proverite `e.target`.

## Pitanja za ponavljanje

1. Šta je događaj? Navedite tri primera događaja na veb stranici.
2. Šta je metoda za obradu događaja?
3. Kako se zove atribut za klik, a kako za dvostruki klik? Kako od imena atributa dobijamo ime događaja?
4. Zašto `onclick="pozdrav"` ne poziva funkciju `pozdrav`?
5. Šta funkcija dobija kada joj iz atributa prosledimo `this`, a šta kada joj prosledimo `event`?
6. Kojim redom se dešavaju `mousedown`, `mouseup` i `click`?
7. Koja je razlika između `onmouseover` i `onmouseenter`? Koji je bolji za efekat pri prelasku mišem?
8. Kako sprečiti da se na desni klik otvori meni pregledača?
9. Šta znače `e.clientX` i `e.offsetX`?
10. Koji način dodavanja događaja se najčešće koristi u realnim projektima i zašto?
