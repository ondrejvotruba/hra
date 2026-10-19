# Ideový plán hry

## 1. Název projektu
**Pixel Drift** (pracovní název: *Top-Down Racer*)

---

## 2. O čem hra je (Marketingový úvod)
Klasická retro závodní hra shora pro jednoho hráče. Žádné zbytečné cutscény ani složité nastavování – sedneš do auta, vybereš si trať a snažíš se projet zatáčky co nejčistším smykem. Cílem je překonat vlastní rekord na trati nebo porazit základní počítačem řízené soupeře, kteří ti nenechají nic zadarmo.

---

## 3. Popis hry

### Jak to funguje a mechaniky:
* **Pohled:** Shora (top-down 2D), kamera drží pozici hráče uprostřed obrazovky.
* **Ovládání a jízda:** Jednoduché arkádové ovládání (šipky / WASD). Auto zrychluje, brzdí a v zatáčkách mírně ustřeluje do smyku podle toho, jak rychle hráč jede.
* **Povrchy a nárazy:** Trať má mantinely, od kterých se auto odrazí a ztratí rychlost. Pokud hráč vyjede mimo asfalt na trávu, auto výrazně zpomalí.

### Co bude ve hře:
* **3 různá auta:**
  * Základní vyvážené auto na začátek.
  * Lehčí/rychlejší sporťák, co má vysokou maximálku, ale hůř se drží v zatáčce.
  * Těžší auto, které tolik nesklouzává z trati a lépe zvládá nárazy.
* **2–3 okruhy:**
  * Jednoduchý cvičný ovál na vyzkoušení řízení.
  * Městská trať s pravoúhlými zatáčkami a úzkými průjezdy.
  * Členitá trať se šikanami.
* **Herní módy:**
  * **Time Trial (časovka):** Jízda o samotě na nejrychlejší čas jednoho kola.
  * **Jednoduchý závod:** Jízda proti 2–3 základním AI autům na 3 kola.

### Cíl hráče:
* Naučit se ovládat auto a projíždět zatáčky v ideální stopě.
* Vyhrát závod proti soupeřům a zajet co nejnižší čas v časovce.

---

## 4. Grafika a zvuky
* **Grafika:** Jednoduchý 2D styl / pixel art. Přehledné sprajty aut a kontrastní barvy tratě, aby bylo na první pohled jasné, kde končí asfalt a začíná tráva. Pokud zbude čas, přidám stopy od pneumatik při smyku.
* **Zvuky:** Základní 8-bit/retro zvuky – tůrování motoru, pískot pneumatik v driftu, zvuk nárazu do mantinelu a odpočet na startu.

---

## 5. Použité technologie
* **Engine:** Godot Engine 4 (2D)
* **Programovací jazyk:** GDScript
* **Grafika:** Aseprite / volně dostupné 2D assety (např. z Kenney.nl na prototypování)
* **Verzování:** Git + GitHub

---

## 6. Dvě hypotézy pro testování po vydání
1. **Hypotéza k ovládání:** Většina hráčů zvládne projet jedno čisté kolo bez nárazu do mantinelu nejpozději při třetím pokusu.
2. **Hypotéza k autům:** Hráči budou častěji volit auto s lepším smykem/ovladatelností než to s nejvyšší maximální rychlostí, protože na technické trati jim usnadní projetí ostrých zatáček.
