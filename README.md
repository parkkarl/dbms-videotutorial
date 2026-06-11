# DBMS videotutorial — skript koos käskudega

**Mootor:** PostgreSQL · **Platvorm:** Fedora Linux (sinu enda masin, mitte konteiner)
**Pikkus:** 4–6 min · **Salvestus:** OBS / Zoom (jaga ainult terminali akent, suurenda font ~16pt)

> **Enne salvestamist:** suurenda terminali kirjasuurust (Ctrl+Shift++), et ekraan oleks loetav.
> Iga lõigu juures: **[ÜTLE]** = mida räägid, **[KIRJUTA]** = mida terminali tipid.
> Vaikseid ootamise kohti (paigaldus) saad pärast LosslessCutiga välja lõigata.

---

## 0:00 – 0:40 · Mis on DBMS ja milleks seda vaja

**[ÜTLE]**
> "Tere! Täna näitan, mis on andmebaasi haldussüsteem ehk DBMS ja kuidas sellega päris algusest peale tööd alustada.
> DBMS — *Database Management System* — on programm, mille ülesanne on andmeid korrastatult hoida ja hallata.
> Kujuta ette, et hoiad õpilaste andmeid laiali eri Exceli failides ja tekstifailides — kiiresti tekib segadus, keegi kirjutab kuupäeva valesti, andmed lähevad vastuollu.
> DBMS lahendab selle: andmed on ühes kohas, kindla struktuuriga, ja süsteem ise valvab, et sinna ei satuks rämpsu.
> Mina kasutan PostgreSQL-i — see on tasuta ja väga levinud andmebaasimootor. Installin selle nüüd Fedora Linuxisse."

---

## 0:40 – 1:40 · Paigaldus ja teenuse käivitamine

**[ÜTLE]**
> "Esimesena paigaldan PostgreSQL-i serveri ja kliendi. Kasutan Fedora paketihaldurit dnf."

**[KIRJUTA]**
```bash
sudo dnf install -y postgresql-server postgresql
```

**[ÜTLE]**
> "Server on valmis, aga seda peab veel lähtestama — see loob andmebaasi failid kettale."

**[KIRJUTA]**
```bash
sudo postgresql-setup --initdb
```

**[ÜTLE]**
> "Nüüd käivitan teenuse ja panen ta ka automaatselt käima iga arvuti käivituse järel. Lõpus kontrollin, et teenus tõesti töötab — peab olema kirjas 'active (running)'."

**[KIRJUTA]**
```bash
sudo systemctl enable --now postgresql
systemctl status postgresql --no-pager
```

> 💡 *Ubuntu/Debiani peal oleks käsk `sudo apt install postgresql` ja teenus käivitub ise.*

---

## 1:40 – 2:20 · Ühendus ja konkreetne algaja viga

**[ÜTLE]**
> "Proovin nüüd andmebaasiga ühenduda käsureakliendiga psql. Teen teadlikult algaja vea: kirjutan lihtsalt `psql`."

**[KIRJUTA]**
```bash
psql
```

**[ÜTLE]**
> "Ja saan veateate: `FATAL: role "park" does not exist`. See on väga tüüpiline algaja viga!
> Põhjus: psql üritab ühenduda minu Linuxi kasutajanimega, aga andmebaasis sellist kasutajat pole.
> PostgreSQL loob paigaldusel kasutaja nimega *postgres*. Seega pean ühenduma selle kasutajana. Parandan ära:"

**[KIRJUTA]**
```bash
sudo -u postgres psql
```

**[ÜTLE]**
> "Nüüd näen viipa `postgres=#` — olen sees! See tähendab, et kirjutan SQL-käske otse andmebaasile."

---

## 2:20 – 2:55 · Loon uue andmebaasi

**[ÜTLE]**
> "Loon uue andmebaasi nimega *kool*. Andmebaas on nagu suur konteiner — siia tulevad sisse kõik tabelid."

**[KIRJUTA]**
```sql
CREATE DATABASE kool;
```

**[ÜTLE]**
> "Vaatan kõik andmebaasid üle käsuga `\l` — minu *kool* on nimekirjas. Nüüd lähen sellesse andmebaasi sisse käsuga `\c kool`."

**[KIRJUTA]**
```sql
\l
\c kool
```

> 💡 *Viip muutub `kool=#` — see näitab, et olen nüüd õiges andmebaasis.*

---

## 2:55 – 4:00 · Loon tabeli, väljad ja andmetüübid (mõisted lahti)

**[ÜTLE]**
> "Nüüd teen tabeli nimega *opilane*. Seletan korraks mõisted:
> **Tabel** on nagu Exceli leht — read ja veerud. Iga rida on üks õpilane.
> **Väli** ehk veerg on üks tunnus, näiteks nimi või sünniaeg.
> **Andmetüüp** ütleb, mis sorti väärtus tohib väljale minna — kas number, tekst või kuupäev.
> Annan igale väljale tüübi:"

**[KIRJUTA]**
```sql
CREATE TABLE opilane (
    id INTEGER PRIMARY KEY,
    nimi VARCHAR(50),
    synniaeg DATE,
    keskmine_hinne NUMERIC(3,1)
);
```

**[ÜTLE]**
> "Põhjendan valikud:
> `id` on **INTEGER** — täisarv, sest see on iga õpilase number ja sobib hästi võtmeks.
> `nimi` on **VARCHAR(50)** — tekst kuni 50 tähemärki, sest nimi on sõnedest.
> `synniaeg` on **DATE** — kuupäev, sest see ON kuupäev.
> `keskmine_hinne` on **NUMERIC(3,1)** — komakohaga number, näiteks 4.5.
> Vaatan tabeli struktuuri üle:"

**[KIRJUTA]**
```sql
\d opilane
```

> 💡 *Algaja viga, mille võid ka näidata: kui unustad SQL-käsu lõppu **semikooloni**, jääb viip `kool-#` ootele ja käsk ei käivitu. Lahendus: kirjuta `;` ja vajuta Enter.*

---

## 4:00 – 4:50 · Sisestan näidisandmed ja näitan, MIKS tüüpe vaja on

**[ÜTLE]**
> "Sisestan paar õpilast. Pane tähele: kuupäeva kirjutan kujul aasta-kuu-päev."

**[KIRJUTA]**
```sql
INSERT INTO opilane (id, nimi, synniaeg, keskmine_hinne)
VALUES (1, 'Mari Maasikas', '2008-04-15', 4.5);

INSERT INTO opilane (id, nimi, synniaeg, keskmine_hinne)
VALUES (2, 'Jaan Tamm', '2007-11-30', 3.8);
```

**[ÜTLE]**
> "Nüüd näitan, miks erinevaid andmetüüpe üldse vaja on. Proovin teadlikult sünniajaks panna teksti 'eile':"

**[KIRJUTA]**
```sql
INSERT INTO opilane (id, nimi, synniaeg) VALUES (3, 'Test Testija', 'eile');
```

**[ÜTLE]**
> "Ja saan vea: `ERROR: invalid input syntax for type date: "eile"`.
> Vaata — see ongi kogu mõte! Kuna väli on tüüpi **DATE**, ei lase andmebaas sinna kirjutada suvalist teksti.
> Kui sünniaeg oleks lihtsalt tekst, võiks keegi kirjutada 'eile' või 'umbes 2008' ja keegi ei märkaks viga.
> DATE-tüüp valvab, et andmed oleksid päris kuupäevad — nii püsivad andmed korras.
> Sama loogika: INTEGER ei luba id-sse tähti, NUMERIC hoiab hinde numbrina. Iga tüüp piirab, mis on lubatud — seepärast neid erinevaid tüüpe ongi vaja."

---

## 4:50 – 5:30 · Kontrollin andmeid ja kokkuvõte

**[ÜTLE]**
> "Vaatan, mis tabelisse jõudis. Vigane rida jäi sisestamata, korralikud on alles."

**[KIRJUTA]**
```sql
SELECT * FROM opilane;
```

**[ÜTLE]**
> "Ja kuna sünniaeg on päris kuupäev, saan teha ka sisulisi päringuid — näiteks kõik, kes on sündinud enne 2008. aastat:"

**[KIRJUTA]**
```sql
SELECT nimi, synniaeg FROM opilane WHERE synniaeg < '2008-01-01';
```

**[ÜTLE]**
> "Kokkuvõtteks: paigaldasime PostgreSQL-i, käivitasime teenuse, lõime andmebaasi *kool* ja tabeli *opilane*.
> Õppisime mõisted — andmebaas on konteiner, tabel on ridade-veergude leht, väli on veerg ja andmetüüp piirab, mis väärtused on lubatud.
> Nägime ka päris näite varal, miks tüüpe vaja on. Väljun nüüd käsuga `\q`. Aitäh!"

**[KIRJUTA]**
```sql
\q
```

---

## Esitamiseks — Kriidi kommentaari mustand (3–5 lauset)

> Selle töö käigus sain aru, et DBMS ei ole lihtsalt koht andmete hoidmiseks, vaid süsteem, mis ise valvab andmete korrektsuse üle. Kõige rohkem jäi meelde, kuidas andmetüüp tegelikult töötab: kui proovisin DATE-väljale kirjutada teksti 'eile', andis andmebaas vea ega lasknud rämpsu sisse — varem ei saanud ma aru, miks tüübivalik üldse oluline on. Õppisin ka, et oma Linuxi kasutajaga ei saa kohe ühenduda, vaid pean kasutama postgres-kasutajat — see oli tüüpiline algaja takistus. Nüüd saan paremini aru erinevusest andmebaasi, tabeli ja välja vahel ning sellest, miks struktuur ja õiged andmetüübid hoiavad andmed usaldusväärsena.

---

## Kiire käskude koondnimekiri (spikker)

```bash
# Paigaldus + käivitus
sudo dnf install -y postgresql-server postgresql
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
systemctl status postgresql --no-pager

# Ühendus (vale → õige)
psql                    # viga: role does not exist
sudo -u postgres psql   # õige
```
```sql
-- Andmebaas
CREATE DATABASE kool;
\l
\c kool

-- Tabel
CREATE TABLE opilane (
    id INTEGER PRIMARY KEY,
    nimi VARCHAR(50),
    synniaeg DATE,
    keskmine_hinne NUMERIC(3,1)
);
\d opilane

-- Andmed
INSERT INTO opilane (id, nimi, synniaeg, keskmine_hinne) VALUES (1, 'Mari Maasikas', '2008-04-15', 4.5);
INSERT INTO opilane (id, nimi, synniaeg, keskmine_hinne) VALUES (2, 'Jaan Tamm', '2007-11-30', 3.8);
INSERT INTO opilane (id, nimi, synniaeg) VALUES (3, 'Test Testija', 'eile');  -- annab vea (DEMO)

-- Kontroll
SELECT * FROM opilane;
SELECT nimi, synniaeg FROM opilane WHERE synniaeg < '2008-01-01';
\q
```
