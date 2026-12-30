# Keturiom rankom

(anksčiau „Mudviejų ratas“)

Pianinas dviem: kasdien paspaudi klavišą ir gauni užduotį. Dar yra mažų žaidimų. Statinis puslapis (GitHub Pages) + Firebase Firestore (projektas `mudvieju-ratas`).

- `index.html` – visa programėlė.
- `uzduotys.js` – pianino užduotys, užkoduotas base64, kad netyčia nepamatytum užduočių. Viduje JSON: `{"a":{"1":[…],…,"5":[…]},"b":…,"c":…,"sk":[…]}` (nuotaika → retumas 1–5 → sąrašas; `sk` – sukaktys). Tekstas arba `["s","klausimas"]`, kai atsako abu. Naujas rašyti tik į sąrašo galą, išmestas keisti į `null`, nes id = nuotaika + retumas + eilės numeris.
- `news.json` – aktualijų užduotys: `[{"id","date":"YYYY-MM-DD","task","url","title"}]`.
- Duomenys saugomi `rooms/<kambario-kodas>/…`; kodą abu įvedat pirmą kartą arba atidarot nuorodą `…/ratas/#kodas`.
- Slaptas klavišas: `rooms/<kodas>/tasks`, dokumentai su `kind: "slaptas"` (`from`, `to`, `key`, `text`, `day`); radus ištrinami.
- Albumo prierašai: `noteA` ir `noteB` atliktos užduoties dokumente `spins/<diena>_<a|b>`.
