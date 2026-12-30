# Mudviejų ratas

Kasdieniai užduočių keisai dviem ir maži žaidimai. Statinis puslapis (GitHub Pages) + Firebase Firestore (projektas `mudvieju-ratas`).

- `index.html` – visa programėlė.
- `uzduotys.js` – keisų turinys, užkoduotas base64, kad netyčia nepamatytum užduočių. Viduje JSON: `{"a":{"1":[…],…,"5":[…]},"b":…,"c":…,"sk":[…]}` (keisas → retumas 1–5 → sąrašas; `sk` – sukaktys). Tekstas arba `["s","klausimas"]`, kai atsako abu. Naujas rašyti tik į sąrašo galą, išmestas keisti į `null`, nes id = keisas + retumas + eilės numeris.
- `news.json` – aktualijų užduotys: `[{"id","date":"YYYY-MM-DD","task","url","title"}]`.
- Duomenys saugomi `rooms/<kambario-kodas>/…`; kodą abu įvedat pirmą kartą arba atidarot nuorodą `…/ratas/#kodas`.
