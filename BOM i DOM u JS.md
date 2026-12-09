# BOM i DOM u JavaScriptu 

Web programiranje · 3. razred, smer IT · Nov 26, 2026 · @Vanja

## 1. BOM i DOM: šta je šta

**JavaScript u pregledaču radi sa dve stvari: sa prozorom pregledača (BOM) i sa stranicom koja se u njemu prikazuje (DOM).**

![StabloDom](objektiProzorBrowser.png)

Sve u velikom okviru pripada objektu `window`. Označeni deo, `document`, jeste DOM.

|  | BOM | DOM |
| --- | --- | --- |
| Pun naziv | Browser Object Model | Document Object Model |
| Šta opisuje | prozor pregledača | stranicu (HTML) |
| Glavni objekat | `window` | `document` |
| Primeri | `alert()`, `location`, `history`, `navigator`, `screen` | `getElementById()`, `textContent`, `style` |

DOM je deo BOM-a: objekat `document` nalazi se u objektu `window`. Zato je `window.document` isto što i `document`.

## 2. BOM: rad sa prozorom pregledača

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
```

## 3. DOM: stranica kao stablo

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

DOM stablo primera · 6 nivoa

Uvlačenje u kodu odgovara nivoima u stablu. 

## 4. Pronalaženje elemenata po id-u i klasi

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

Ako želimo da pristupimo samo jednom određenom elementu niza (samo pod uslovom da znamo da on postoji):

```js
const znamenitosti = document.getElementsByClassName("znamenitost");
znamenitosti[1].style.color = "red";
znamenitosti[2].style.fontWeight = "bold";
```

## 5. Menjanje teksta i izgleda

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
- Vrednost je UVEK tekst pod navodnicima, sa jedinicom: `"24px"`, a ne `24`.

## 6. Primer: DOM

Napravi folder `dom` i u njemu fajl `index.html`, zatim otvori `index.html` u pregledaču.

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
  <p class="napomena">Prva napomena.</p>
  <p class="napomena">Druga napomena.</p>

  <script>
    // upisujemo ime u naslov 
    const naslov = document.getElementById("pozdrav");    
      naslov.textContent = "Zdravo, Marko";    

    // bojimo sve napomene
    const napomene = document.getElementsByClassName("napomena");
    for (let i = 0; i < napomene.length; i++) {
      napomene[i].style.color = "darkorange";
    }
  </script>
</body>
</html>
```

## 7. Česte greške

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

## 8. Zadaci za vežbu

### Vežba 1 - DOM u konzoli

Napravi fajl `vezba.html`, otvori ga u pregledaču i zadatke rešavaj u konzoli.

```html
<!DOCTYPE html>
<html lang="sr">
<head>
  <meta charset="UTF-8">
  <title>Vežba: DOM</title>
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

1. U paragraf sa id-om `opis` upiši jednu rečenicu o tom gradu.
2. Oboji sve znamenitosti u plavo (petlja).
3. Kutiji daj belu boju slova, zelenu pozadinu i slova od 24px.
4. Promeni tekst poslednje znamenitosti. Broj elemenata ne piši ručno, nego ga izračunaj preko `length`.
5. Sakrij obe napomene (petlja i `display`).
