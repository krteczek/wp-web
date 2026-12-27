# wp.krteczek.cz — zdroje textů webu

Prezentační web pro pluginy WP Texy! a WP Texyla. Web sám běží na
WordPressu, dogmaticky na vlastních pluginech: obsah psaný v Texy přes
WP Texy!, editovaný Texylou přes WP Texyla.

Repozitář je krteczek/wp-web.

## Jak se texty dostanou na web

Články žijí tady v Gitu k nahlédnutí a na web se vkládají copy/paste do
Texyly jako normální pisálek. Žádný importní ani exportní mechanismus:
import bez přihlášeného uživatele by snapshot článku srazil na guest
profil a články by přišly o nadpisy, tabulky a obrázky.

Co je na webu, to je tady doslova. Když se článek na webu upraví,
opraví se i tady, a naopak. Zdroje článků o pluginech jsou veřejné,
aby lidé viděli, že to prostě funguje a jak.

Formát článků je rovnou Texy jako `.txt`. Markdown zůstává pro GitHub
README a dokumentaci pluginů, sem nepatří.

## Struktura

```
content/    Texy zdroje stránek a článků, jeden soubor = jeden text
INSTALACE.md checklist instalace produkčního webu krok za krokem
README.md   tento soubor
```

Živý výpis hodnot na stránce Nastavení a JSON zajišťuje samostatný
plugin WP Texy Config (krteczek/wp-texy-config, veřejný, ale
nepropagovaný) přes shortcode `[wp_texy_config]` a adresu
`/wp-json/wp-texy-config/v1/config`. WordPress a pluginy se
aktualizují z administrace, později z WordPress.org.

## První texty

Titulek stránky žije ve WordPressu mimo Texy zdroj, proto `.txt`
soubory obsahují jen tělo textu, přesně k vložení do editoru.

| Soubor | Titulek ve WordPressu | Navržený slug |
|---|---|---|
| `content/uvod.txt` | (úvodní stránka) | `/` |
| `content/wp-texy.txt` | WP Texy! | `/wp-texy/` |
| `content/wp-texyla.txt` | WP Texyla | `/wp-texyla/` |
| `content/ukazka-syntaxe-a-komentaru.txt` | Ukázka syntaxe a komentářů | `/ukazka-syntaxe-a-komentaru/` |
| `content/nastaveni.txt` | Nastavení | `/nastaveni/` |
| `content/proc-texy-vzniklo.txt` | Proč Texy vzniklo | `/proc-texy-vzniklo/` |

Texty vycházejí z vydané dokumentace a readme pluginů WP Texy! 0.2.0
a WP Texyla 0.1.0. Vnitřní odkazy míří na navržené slugy výše.

## Otevřená rozhodnutí

- Zda texty zůstanou v `content/`, nebo přibude dělení na stránky
  a články.
- Tvar odkazu z článku na jeho zdrojový text tady v Gitu.
- Jazyky webu (zatím jen česky), téma a načasování založení subdomény.
