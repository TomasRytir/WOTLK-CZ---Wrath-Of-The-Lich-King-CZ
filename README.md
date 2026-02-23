# WOTLK-CZ---Wrath-Of-The-Lich-King-CZ
Český lokalizační addon pro World of Warcraft 3.3.5a (Wrath of the Lich King)

# WoWCZ

### Český lokalizační addon pro World of Warcraft 3.3.5a (Wrath of the Lich King)

WoWCZ je klientský addon pro **World of Warcraft 3.3.5a (build 12340)**,
který poskytuje českou lokalizaci vybraných herních textů bez nutnosti
úprav herního klienta, MPQ archivů nebo serverové databáze.

Projekt je navržen jako čistě klientské řešení testované na soukromém
serveru autora.
Addon je retroported do verze 3.3.5a a původní překlady již  vylepšené a upravené (debugované) jsou z https://www.komunitni-preklady.org/.
------------------------------------------------------------------------

## 🎯 Cíle projektu

-   Česká lokalizace vybraných herních prvků\
-   100% klientské řešení (bez zásahu do serveru)\
-   Zachování původní herní logiky\
-   Bez modifikace questové struktury nebo databáze\
-   Modulární a rozšiřitelná architektura

------------------------------------------------------------------------

## ✨ Funkce

### 🗡 Překlad itemů

-   Český překlad názvů itemů\
-   Překlad tooltipů\
-   Úprava zobrazení v inventáři

⚠ **Upozornění:**\
Addon obsahuje překlady itemů, jejichž názvy nebo struktura se mohou
lišit na jiných serverech.\
Projekt byl testován na soukromém serveru autora. Na jiných serverech
může docházet k odlišnostem (custom itemy, jiná databáze, jiné názvy).
Což nezasahuje do defaultních textů úkolů a quest journal ve hře. 
Addon jen přidává tooltip u některých itemů s nedokončeným překladem vázaný na ID itemů původního serveru na kterém byl addon testován.

------------------------------------------------------------------------

### 📜 Questy

Addon **nezasahuje do questové logiky ani quest databáze**.\
Neprovádí úpravy DBC ani serverových textů. Zachovává původní herní
strukturu.

------------------------------------------------------------------------

### 💬 Další textové prvky

-   Přepis vybraných textových prvků\
-   Dynamická náhrada textu na straně klienta

------------------------------------------------------------------------

## ⚙ Technická architektura

WoWCZ pracuje výhradně na klientské straně pomocí:

-   Event hooků\
-   Textových filtrů\
-   Bez zásahu do Blizzard XML\
-   Bez přepisování chráněných funkcí

Addon:

-   ❌ Nemění DBC soubory\
-   ❌ Nemění MPQ archivy\
-   ❌ Nemění serverovou databázi\
-   ❌ Nezasahuje do questové logiky\
-   ❌ Nemění herní mechaniky

------------------------------------------------------------------------

## 📂 Struktura projektu

WoWCZ/ │ ├── WoW_Core.lua\
├── WoW_Items.lua\
├── WoW_Tooltips.lua\
├── Data/\
├── Libs/\
└── WoWCZ.toc

------------------------------------------------------------------------

## 📦 Instalace

1.  Stáhni poslední verzi z Releases.\
2.  Rozbal složku `WoWCZ`.\
3.  Umísti ji do:

World of Warcraft 3.3.5a/Interface/AddOns/

4.  Aktivuj addon ve výběru postavy.

------------------------------------------------------------------------

## 🔍 Kompatibilita

  Komponenta           Stav
  -------------------- ----------------------------------
  WoW 3.3.5a (12340)   ✅ Podporováno
  AzerothCore          ⚠ Testováno na soukromém serveru
  TrinityCore          ⚠ Může vyžadovat úpravy
  Retail WoW           ❌ Nepodporováno

------------------------------------------------------------------------

## ⚠ Omezení
-   Občas se nenačte překlad popisu pod minimapou "quest trackeru" to se dá opravit        refreshovaním addonu - kliknutí na quest v quest trackeru.
-   Překlady itemů nemusí odpovídat jiným serverům.\
-   Custom databáze mohou způsobit nesoulad názvů.\
-   Addon je optimalizován pro prostředí, ve kterém byl vyvíjen.

------------------------------------------------------------------------

## 🐛 Debugování

Zapnutí chybových hlášení addonů:

/console scriptErrors 1\
/reload

------------------------------------------------------------------------

## 🚧 Stav projektu

Projekt je vyvíjen a průběžně rozšiřován.\
Primárním cílem je stabilita a čisté klientské řešení bez zásahu do
herního jádra.

------------------------------------------------------------------------

## 📜 Licence

Určeno pro nekomerční použití.\
World of Warcraft® je ochranná známka společnosti Blizzard
Entertainment, Inc.
