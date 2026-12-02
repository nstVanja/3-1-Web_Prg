# BOM i DOM u JavaScriptu 

Web programiranje · 3. razred, smer IT · Nov 26, 2026 · @Vanja

## 1. BOM i DOM: šta je šta

**JavaScript u pregledaču radi sa dve stvari: sa prozorom pregledača (BOM) i sa stranicom koja se u njemu prikazuje (DOM).**

&#91;embedded content: BOM i DOM · objekti u prozoru pregledača\]

Sve u velikom okviru pripada objektu `window`. Označeni deo, `document`, jeste DOM.

|  | BOM | DOM |
| --- | --- | --- |
| Pun naziv | Browser Object Model | Document Object Model |
| Šta opisuje | prozor pregledača | stranicu (HTML) |
| Glavni objekat | `window` | `document` |
| Primeri | `alert()`, `location`, `history`, `navigator`, `screen` | `getElementById()`, `textContent`, `style` |

DOM je deo BOM-a: objekat `document` nalazi se u objektu `window`. Zato je `window.document` isto što i `document`.

## 2. Kako radimo: konzola pregledača

**U ovoj lekciji JavaScript kucamo u konzoli pregledača i odmah vidimo rezultat.**

1. Otvori stranicu i pritisni F12 (ili desni klik → Inspect / Pregledaj).
2. Izaberi karticu Console.
3. Otkucaj naredbu i pritisni Enter. Rezultat se odmah ispiše.
4. Strelicom ↑ vraćaš prethodnu naredbu, pa ne moraš sve da kucaš ponovo.

U konzoli je dovoljno da napišeš `document.title` i vrednost se ispiše. Kad isti kod pišeš u .js fajlu, rezultat vidiš samo ako koristiš `console.log(document.title)`.

Ako Chrome ne dozvoli da nalepiš kod u konzolu, otkucaj `allow pasting` i pritisni Enter.

**Zapamti:** promene napravljene iz konzole su privremene. Kad osvežiš stranicu (F5), sve je opet kao u HTML fajlu.

## 3. BOM: rad sa prozorom pregledača

**Sve što se tiče prozora pregledača nalazi se u objektu `window`.** U njemu su i objekti `location`, `history`, `navigator` i `screen`.

### Objekat window

```js
window.innerWidth        // širina prozora u px
window.innerHeight       // visina prozora u px

window.alert("Zdravo!")  // isto što i:
alert("Zdravo!")
```

Reč `window.` može da se izostavi, pa pišemo kraće: `alert()` umesto `window.alert()`.

### Prozorčići: alert, confirm i prompt

| Naredba | Šta prikaže | Šta vraća |
| --- | --- | --- |
| `alert("Poruka")` | poruku i dugme OK | ništa |
| `confirm("Pitanje?")` | pitanje, OK i Otkaži | `true` (OK) ili `false` (Otkaži) |
| `prompt("Pitanje?")` | pitanje i polje za unos | upisani tekst, ili `null` za Otkaži |

```js
const ime = prompt("Kako se zoveš?");
alert("Zdravo, " + ime + "!");
```

`prompt` uvek vraća tekst, čak i kad korisnik upiše broj. Za računanje ga pretvori u broj:

```js
const godina = prompt("Koje godine si rođen?");
godina + 1           // "2008" + 1 daje "20081"
Number(godina) + 1   // 2009
```

### location i history

`location` je adresa otvorene stranice, a `history` istorija stranica posećenih u ovoj kartici.

```js
location.href           // cela adresa stranice
location.hostname       // samo domen, npr. www.google.com
location.reload()       // ponovo učitaj stranicu
location.href = "https://www.google.com"   // idi na drugu adresu

history.back()          // kao dugme Nazad
history.forward()       // kao dugme Napred
```

Kad je stranica otvorena iz fajla (adresa počinje sa `file:///`), `location.hostname` je prazan. Isprobaj ga na pravom sajtu.

### navigator i screen

```js
navigator.language      // jezik pregledača, npr. "sr" ili "en-US"
navigator.onLine        // true ako ima interneta
navigator.userAgent     // opis pregledača i operativnog sistema

screen.width            // širina ekrana u px, npr. 1920
screen.height           // visina ekrana u px, npr. 1080
```

`screen.width` je širina celog monitora i ne menja se kad smanjiš prozor. `window.innerWidth` je širina dela prozora u kome je stranica i menja se zajedno sa prozorom.

## 4. DOM: stranica kao stablo

**DOM (Document Object Model) je stablo objekata koje pregledač napravi od HTML-a stranice.** Na ekranu se uvek prikazuje DOM, a ne HTML fajl. Kad JavaScript promeni DOM, promena se odmah vidi.

Svaki tag postaje objekat (element), a tag napisan unutar drugog taga postaje njegovo dete. Na vrhu stabla je objekat `document`, preko koga JavaScript stiže do svih elemenata. Pogledaj ovaj HTML i stablo koje pregledač od njega napravi:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Moja stranica</title>
  </head>
  <body>
    <h1>Dobrodošli</h1>
    <ul>
      <li>HTML</li>
      <li>CSS</li>
    </ul>
  </body>
</html>
```

![StabloDom](domStabloPrimera.png)
&#91;DOM stablo primera · 6 nivoa\]

Uvlačenje u kodu odgovara nivoima u stablu. Tekst unutar taga je poseban, tekstualni čvor (isprekidani okvir).

## 5. Pronalaženje elemenata po id-u i klasi

**Pre nego što promeniš element, moraš da ga pronađeš.** Za početak učimo dva načina: po id-u i po klasi.

| Metoda | Šta traži | Šta vraća | Ako takvog nema |
| --- | --- | --- | --- |
| `document.getElementById("naslov")` | element sa id="naslov" | jedan element | `null` |
| `document.getElementsByClassName("znamenitost")` | sve elemente sa klasom znamenitost | kolekciju elemenata | praznu kolekciju |

### Podsetnik: id i class

```html
<h1 id="naslov">Moj omiljeni grad</h1>
<ul>
  <li class="znamenitost">Tvrđava</li>
  <li class="znamenitost">Muzej</li>
  <li class="znamenitost">Park</li>
</ul>
```

- **id** — isti id sme da ima samo jedan element na stranici.
- **class** — istu klasu može da ima više elemenata.

### Element po id-u: getElementById

```js
const naslov = document.getElementById("naslov");

naslov.textContent                  // pročitaj tekst
naslov.textContent = "Novi Sad";    // promeni tekst
naslov.style.color = "darkblue";    // promeni boju
```

- Id se piše bez tarabe: `getElementById("naslov")`, a ne `("#naslov")`. Taraba se piše samo u CSS-u.
- Ime metode piše se tačno ovako: `getElementById`, sa malim d u Id. Jedno pogrešno slovo daje grešku.
- Pronađeni element čuvamo u konstanti, da ga ne bismo tražili svaki put iznova.

### Elementi po klasi: getElementsByClassName

```js
const znamenitosti = document.getElementsByClassName("znamenitost");

znamenitosti.length                            // koliko ih ima: 3
znamenitosti[0]                                // prvi element (brojimo od 0)
znamenitosti[2].textContent = "Gradski park";  // promeni treći
```

- U imenu je **Elements**, sa s, jer metoda vraća više elemenata.
- Klasa se piše bez tačke: `("znamenitost")`, a ne `(".znamenitost")`.
- Elementi u kolekciji su numerisani od 0, isto kao u nizu.

### Svi elementi odjednom: for petlja

Kolekcija nema svoj stil, pa naredba `znamenitosti.style.color = "green"` javlja grešku. Stil ima svaki element posebno, zato kroz kolekciju prolazimo petljom:

```js
const znamenitosti = document.getElementsByClassName("znamenitost");

for (let i = 0; i < znamenitosti.length; i++) {
  znamenitosti[i].style.color = "green";
}
```

## 6. Menjanje teksta i izgleda

**Kad imaš element, tekst mu menjaš preko `textContent`, a izgled preko `style`.**

### Tekst: textContent i innerHTML

```js
const opis = document.getElementById("opis");

opis.textContent = "Grad na <b>Dunavu</b>";   // tagovi se vide kao tekst
opis.innerHTML = "Grad na <b>Dunavu</b>";     // reč Dunavu je podebljana
```

| Svojstvo | Šta radi | Kada ga koristiš |
| --- | --- | --- |
| `textContent` | čita i upisuje čist tekst | kad god menjaš tekst |
| `innerHTML` | čita i upisuje HTML; pregledač tumači tagove | samo za HTML koji si sam napisao |

**Bezbednost:** tekst koji je upisao korisnik (na primer iz `prompt`-a) nikad ne ubacuj preko `innerHTML`. Ako korisnik upiše HTML sa skriptom, pregledač će je izvršiti (napad se zove XSS). Takav tekst uvek upisuj preko `textContent`.

### Izgled: style

```js
const kutija = document.getElementById("kutija");

kutija.style.color = "white";
kutija.style.backgroundColor = "teal";   // CSS: background-color
kutija.style.fontSize = "24px";          // CSS: font-size
kutija.style.display = "none";           // sakrij element
kutija.style.display = "block";          // ponovo ga prikaži

document.body.style.backgroundColor = "lightyellow";   // pozadina cele stranice
```

- Ime CSS svojstva sa crticom piše se spojeno, a sledeća reč počinje velikim slovom: `font-size` postaje `fontSize`. Takav zapis zove se camelCase.
- Vrednost je uvek tekst pod navodnicima, sa jedinicom: `"24px"`, a ne `24`.

## 7. Primer: BOM i DOM zajedno

**Stranica pita korisnika za ime, upisuje ga u naslov, prikazuje širinu ekrana i boji napomene.** Ovo je jedini primer u lekciji koji pišemo u fajlovima, a ne u konzoli.

Napravi folder `bom-dom` i u njemu dva fajla. Kad ih sačuvaš, otvori `index.html` u pregledaču.

**index.html**

```html
<!DOCTYPE html>
<html lang="sr">
<head>
  <meta charset="UTF-8">
  <title>BOM i DOM</title>
</head>
<body>
  <h1 id="pozdrav">Zdravo!</h1>
  <p>Širina ekrana: <span id="sirina"></span> px</p>
  <p class="napomena">Prva napomena.</p>
  <p class="napomena">Druga napomena.</p>
  <script src="skripta.js"></script>
</body>
</html>
```

**skripta.js**

```js
// 1. BOM: pitamo korisnika za ime
const ime = prompt("Kako se zoveš?");

// 2. DOM: upisujemo ime u naslov (ako ga je upisao)
const naslov = document.getElementById("pozdrav");
if (ime) {
  naslov.textContent = "Zdravo, " + ime + "!";
}

// 3. BOM + DOM: širina ekrana na stranici
document.getElementById("sirina").textContent = screen.width;

// 4. DOM: bojimo sve napomene
const napomene = document.getElementsByClassName("napomena");
for (let i = 0; i < napomene.length; i++) {
  napomene[i].style.color = "darkorange";
}
```

Na šta obratiti pažnju:

- **`if (ime)`** — ako korisnik klikne Otkaži, `prompt` vraća `null`, a ako ništa ne upiše, vraća prazan tekst. U oba slučaja naslov ostaje „Zdravo!“.
- **Tag `<script>` je na kraju**, neposredno pre `</body>`. Pregledač čita HTML odozgo nadole, pa kad stigne do skripte, svi elementi iznad nje već postoje. Da je skripta u `<head>`, `getElementById` bi vratio `null`.

## 8. Česte greške

**Kad nešto ne radi, pročitaj poruku u konzoli.** `null` ili prazna kolekcija znače da element nije pronađen, a „is not a function“ da je ime metode pogrešno napisano.

| Napisano | Šta se desi | Ispravno |
| --- | --- | --- |
| `getElementByID("naslov")` | greška: „… is not a function“ | `getElementById` — Id sa malim d |
| `getElementById("#naslov")` | vraća `null` | `getElementById("naslov")` — bez tarabe |
| `getElementByClassName("stavka")` | greška: „… is not a function“ | `getElementsByClassName` — sa s |
| `getElementsByClassName(".stavka")` | prazna kolekcija (length je 0) | `getElementsByClassName("stavka")` — bez tačke |
| `stavke.style.color = "red"` (kolekcija) | greška: „Cannot set properties of undefined“ | petljom: `stavke[i].style.color = "red"` |
| `kutija.style.font-size = "20px"` | greška: „Invalid left-hand side in assignment“ | `kutija.style.fontSize = "20px"` |
| `kutija.style.fontSize = 20` | ništa se ne promeni | `kutija.style.fontSize = "20px"` |
| `prompt(…)` pa `godina + 1` | `"2008" + 1` daje `"20081"` | `Number(godina) + 1` |

## 9. Pitanja za proveru znanja

Odgovori u svesci, svojim rečima. Ako ne znaš odgovor, vrati se na deo lekcije naveden u zagradi.

1. Šta je BOM, a šta DOM? (deo 1)
2. Koji je glavni objekat BOM-a, a koji DOM-a? (deo 1)
3. Zašto promena napravljena u konzoli nestane posle osvežavanja stranice? (deo 2)
4. Šta vraća `confirm` kad korisnik klikne OK, a šta kad klikne Otkaži? (deo 3)
5. Šta vraća `prompt` ako korisnik upiše 15? A ako klikne Otkaži? (deo 3)
6. Kako saznaš adresu stranice, a kako jezik pregledača? (deo 3)
7. Koja je razlika između `screen.width` i `window.innerWidth`? (deo 3)
8. Koja je razlika između `getElementById` i `getElementsByClassName`? (deo 5)
9. Šta vraća `getElementById` ako na stranici nema elementa sa tim id-om? (deo 5)
10. Zašto `stavke.style.color = "red"` ne radi kad su stavke dobijene po klasi? Kako se to radi ispravno? (deo 5)
11. Zašto tekst koji je korisnik upisao ne ubacujemo preko `innerHTML`? (deo 6)
12. Kako se u JavaScriptu piše CSS svojstvo `background-color`? (deo 6)

## 10. Zadaci za vežbu

**Vežbe 1 i 2 radiš u konzoli, a vežbu 3 u fajlovima.** Posle svake naredbe pogledaj šta se promenilo na stranici ili šta je ispisano u konzoli.

### Vežba 1 — BOM u konzoli

Otvori bilo koju stranicu, pa u konzoli:

1. Prikaži `alert` sa svojim imenom i prezimenom.
2. Pitaj `confirm`-om „Da li voliš JavaScript?“ i pogledaj šta vraća za OK, a šta za Otkaži.
3. `prompt`-om pitaj za godinu rođenja i `alert`-om ispiši koliko imaš godina.
4. Ispiši adresu stranice i jezik pregledača.
5. Uporedi `screen.width` i `window.innerWidth`. Smanji prozor i ponovi.
6. Otvori dve stranice jednu za drugom u istoj kartici, pa se naredbom vrati na prvu.
7. `prompt`-om pitaj za ime grada, pa ga ispiši u poruci „Tvoj grad: …“.

### Vežba 2 — DOM u konzoli

Napravi fajl `vezba.html`, otvori ga u pregledaču i zadatke rešavaj u konzoli.

```html
<!DOCTYPE html>
<html lang="sr">
<head>
  <meta charset="UTF-8">
  <title>Vežba: BOM i DOM</title>
</head>
<body>
  <h1 id="naslov">Moj omiljeni grad</h1>
  <p id="opis">Ovde ide kratak opis grada.</p>
  <ul>
    <li class="znamenitost">Tvrđava</li>
    <li class="znamenitost">Muzej</li>
    <li class="znamenitost">Park</li>
  </ul>
  <p class="napomena">Napomena 1: proveri radno vreme.</p>
  <p class="napomena">Napomena 2: ponesi kartu.</p>
  <div id="kutija">Kutija za vežbu stila</div>
  <p id="info"></p>
</body>
</html>
```

1. Promeni naslov u ime svog grada.
2. U paragraf sa id-om `opis` upiši jednu rečenicu o tom gradu.
3. Ispiši koliko ima elemenata sa klasom `znamenitost`.
4. Oboji sve znamenitosti u plavo (petlja).
5. Kutiji daj belu boju slova, zelenu pozadinu i slova od 24px.
6. U paragraf `info` upiši širinu i visinu ekrana (BOM + DOM).
7. Promeni tekst poslednje znamenitosti. Broj elemenata ne piši ručno, nego ga izračunaj preko `length`.
8. Sakrij obe napomene (petlja i `display`).
9. `prompt`-om pitaj za omiljenu boju na engleskom (npr. `pink`) i oboji pozadinu stranice tom bojom.

### Vežba 3 — Moja vizitkarta (fajlovi, teža)

Napravi stranicu `vizitkarta.html` sa naslovom `<h1 id="ime">`, tri paragrafa sa klasom `hobi` i paragrafom `<p id="ekran">`. Na kraj stranice, neposredno pre `</body>`, dodaj `<script src="vizitkarta.js"></script>`, a u fajlu `vizitkarta.js`:

1. `prompt`-om pitaj za ime i upiši ga u naslov, ali samo ako je nešto upisano.
2. `confirm`-om pitaj „Da li želiš tamnu pozadinu?“. Ako je odgovor OK, pozadinu stranice oboji tamno, a slova svetlo.
3. Sve hobije oboji istom bojom i povećaj im slova (petlja).
4. U paragraf `ekran` upiši širinu i visinu ekrana i jezik pregledača.
