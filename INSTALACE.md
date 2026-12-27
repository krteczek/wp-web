# Checklist instalace wp.krteczek.cz

Produkční WordPress na hostingu, dogmaticky na vlastních pluginech.
Texty se vkládají copy/paste z `content/` jako normální pisálek.
Odškrtávat shora dolů; co je označené jako rozhodnutí, se před
instalací ještě musí rozhodnout.

## 0. Předpoklady

- [ ] Loginy na hosting po ruce (administrace, případně SSH/FTP).
- [ ] Hosting umí PHP 8.4+ a rozšíření mbstring (Texy ho vyžaduje,
      plugin bez něj odmítne nastartovat).
- [ ] HTTPS pro subdoménu je k dispozici.

## 1. Subdoména a databáze

- [ ] Založit subdoménu `wp.krteczek.cz` s vlastním document rootem.
- [ ] Nastavit PHP 8.4+ pro subdoménu a ověřit mbstring.
- [ ] Založit samostatnou databázi a uživatele jen pro tento web.
- [ ] Zapnout HTTPS certifikát pro `wp.krteczek.cz` a přesměrování
      z HTTP na HTTPS.

## 2. Čistý WordPress

- [ ] Vlastní čistá instalace WordPressu 7.x (min. 7.0, testováno
      do 7.2; 6.x a 8.x pluginy odmítají), ne instalace nabízená
      hostingem. Rozhodnutí vlastní vs. hostingová instalace zatím
      nepadlo, doporučení je vlastní čistá.
- [ ] Jazyk webu čeština, časové pásmo Europe/Prague.
- [ ] Admin účet s jiným jménem než `admin` a silným heslem.
- [ ] Trvalé odkazy: název příspěvku (`/%postname%/`), ať slugy
      z README sedí.
- [ ] Smazat ukázkový příspěvek, stránku a komentář, nepoužívaná
      témata a pluginy (Hello Dolly apod.).
- [ ] Téma: jednoduché standardní blokové téma, žádné úpravy kódu,
      ať je vidět, že pluginy fungují na standardu. Konkrétní téma
      je otevřené rozhodnutí.

## 3. Pluginy z vydaných ZIPů

Produkce běží na tom, co dostanou uživatelé, ne na gitu.

- [ ] Stáhnout `wp-texy.zip` z vydání
      https://github.com/krteczek/wp-texy/releases/tag/v0.2.0
      a nainstalovat přes Pluginy → Přidat nový → Nahrát plugin.
- [ ] Aktivovat WP Texy! a zkontrolovat, že v administraci není
      žádná chyba o verzi WordPressu, PHP ani mbstring.
- [ ] Stáhnout `wp-texyla.zip` z vydání
      https://github.com/krteczek/wp-texyla/releases/tag/v0.1.0
      a nainstalovat stejně. WP Texyla vyžaduje aktivní WP Texy!.
- [ ] Aktivovat WP Texyla.

## 4. Nastavení WP Texy!

Nastavení → WP Texy!, hodnoty, které bude ukazovat stránka
Nastavení a podle kterých jde web reprodukovat:

- [ ] Typy obsahu: příspěvky a stránky (post, page).
- [ ] Komentáře v Texy: zapnout vědomě. Guest komentáře s editorem
      jsou ukázka a prodejní argument webu, ne nehoda.
- [ ] Popisy termínů: zapnuto.
- [ ] Nejvyšší úroveň nadpisů: H2.
- [ ] Typografie: zapnuto. Dělení slov: zapnuto.
- [ ] Délka úryvku: 55 slov.

## 5. Komentáře a moderace

- [ ] Nastavení → Komentáře: komentáře hostů povolené, každý
      komentář čeká na schválení, dokud se neosvědčí opak.
- [ ] Rozhodnout antispam. Zatím nerozhodnuto; do rozhodnutí stačí
      ruční schvalování, spam se nemaže sám.
- [ ] Ověřit jako odhlášený návštěvník: v komentářovém formuláři
      je Texyla editor, náhled funguje, kódový blok se v náhledu
      i po odeslání zobrazí formátovaně a odkaz v čekajícím
      komentáři není klikací.

## 6. Stránky z textů

Každý text z `content/` vložit copy/paste do Texyly, titulek
a slug podle tabulky v README:

- [ ] Úvodní stránka z `content/uvod.txt`, nastavit jako statickou
      úvodní stránku (Nastavení → Zobrazování).
- [ ] WP Texy! (`/wp-texy/`) z `content/wp-texy.txt`.
- [ ] WP Texyla (`/wp-texyla/`) z `content/wp-texyla.txt`.
- [ ] Ukázka syntaxe a komentářů (`/ukazka-syntaxe-a-komentaru/`)
      z `content/ukazka-syntaxe-a-komentaru.txt`, komentáře na
      stránce povolené.
- [ ] Proč Texy vzniklo (`/proc-texy-vzniklo/`)
      z `content/proc-texy-vzniklo.txt`.
- [ ] Nastavení (`/nastaveni/`) z `content/nastaveni.txt`.
      Živý výpis hodnot a JSON zajišťuje plugin WP Texy Config:
      nainstalovat ZIP, aktivovat a v Nastavení → WP Texy Config
      vědomě zapnout zveřejnění. Shortcode je v textu stránky
      v `/--html` bloku, aby ho Texy nesežrala jako odkaz.
- [ ] Menu: WP Texy!, WP Texyla, Ukázka, Proč Texy vzniklo,
      Nastavení.
- [ ] Proklikat všechny vnitřní odkazy v textech, slugy musí sedět.

## 7. Kontrola a provoz

- [ ] Otevřít web odhlášený a z mobilu: úvod, stránky, komentář
      hosta, náhled v Texyle.
- [ ] Ověřit, že se v článcích správně sází typografie (uvozovky,
      pomlčky, pevné mezery) a nadpisy začínají na H2.
- [ ] Zálohování: databáze i soubory, aspoň ruční záloha před
      každou aktualizací pluginů.
- [ ] Aktualizace WordPressu a pluginů z administrace; až budou
      pluginy na WordPress.org, aktualizovat odtud.
- [ ] Kód webu (téma, případný mu-plugin) nasazovat git pull-em
      z tohoto repa na hosting. Pozor na serverové PHP: výchozí
      CLI PHP na hostingu je staré, composer pouštět jako
      `php8.5 (which composer) install --no-dev`, nikdy
      `composer update` na serveru.

## Otevřená rozhodnutí

- Vlastní čistá instalace vs. instalace hostingu (doporučení:
  vlastní čistá).
- Konkrétní téma webu.
- Antispam a míra moderace guest komentářů.
- Tvar odkazu z článku na jeho zdrojový text v tomto repu.
- Jazyky webu (zatím jen česky).
