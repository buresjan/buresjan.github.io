---
title: "01LIP & 01YLIP – Lineární programování / Linear Programming"
local_title: "01LIP – Lineární programování"
collection: teaching
type: "Lecture + Exercises"
local_type: "Akademický rok 2026/27, 2+1 z, zk"
header_lines:
  - "Akademický rok 2026/27, 2+1 z, zk; 3 kredity"
  - "Přednášky: pátek 9:00–10:40, T-301"
  - "Cvičení: vybrané pátky 11:00–11:50, T-115"
summary: "Úvod do lineárního programování: formulace úloh, simplexová metoda, dualita, analýza citlivosti a aplikace. / Introduction to linear programming: problem formulation, the simplex method, duality, sensitivity analysis, and applications."
permalink: /teaching/01lip
date: 2026-09-01
lang: cs
---

<p lang="en">For the English version of the course, scroll down or <a href="#english">jump to the English section</a>.</p>

[Oficiální sylabus předmětu: Lineární programování (Bílá kniha)](https://bilakniha.cvut.cz/cs/predmet11339905.html#gsc.tab=0){:target="_blank" rel="noopener"}

<section class="lp-schedule" lang="cs" aria-labelledby="terminy-vyuky">
  <h2 id="terminy-vyuky">Termíny výuky</h2>
  <div class="lp-schedule-scroll" role="region" aria-label="Přehled výuky" tabindex="0">
  <table>
    <caption>Pátky v zimním semestru 2026/27</caption>
    <thead>
      <tr><th scope="col">Datum<small>2026</small></th><th scope="col">Přednáška<small class="lp-time">9:00–10:40</small><small class="lp-room">T-301</small></th><th scope="col" class="lp-topics">Probraná témata</th><th scope="col" class="lp-textbook">Studijní text</th><th scope="col">Cvičení<small class="lp-time">11:00–11:50</small><small class="lp-room">T-115</small></th></tr>
    </thead>
    <tbody>
      <tr><th scope="row">25. 9.</th><td><span class="lp-session">P1</span></td><td class="lp-topics">Formulace LP, přípustné a optimální řešení, převody mezi tvary.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=section.1.1" aria-label="Studijní text: § 1.1">§ 1.1</a>, <a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=section.1.2" aria-label="Studijní text: § 1.2">§ 1.2</a></td><td><span aria-label="Cvičení se nekoná">—</span></td></tr>
      <tr><th scope="row">2. 10.</th><td><span class="lp-session">P2</span></td><td class="lp-topics">Konvexita, mnohostěny, báze a bázická přípustná řešení.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=chapter.2" aria-label="Studijní text: Kap. 2">Kap. 2</a></td><td><a class="lp-session" href="{{ '/files/01lip/cv01.zip' | relative_url }}" download="cv01.zip" title="Stáhnout klíčky, zadání cv01 a řešení (ZIP)" aria-label="Cvičení 1: stáhnout klíčky, zadání a řešení v ZIP">C1</a></td></tr>
      <tr><th scope="row">9. 10.</th><td><span class="lp-session">P3</span></td><td class="lp-topics">Bázická přípustná řešení, degenerace a základní věta LP.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=section.2.2" aria-label="Studijní text: § 2.2">§ 2.2</a>, <a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=section.3.1" aria-label="Studijní text: § 3.1">§ 3.1</a></td><td><span aria-label="Cvičení se nekoná">—</span></td></tr>
      <tr><th scope="row">16. 10.</th><td><span class="lp-session">P4</span></td><td class="lp-topics">Opakování bázických přípustných řešení a degenerace; grafické řešení úloh.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=section.2.2" aria-label="Studijní text: § 2.2">§ 2.2</a>, <a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=section.3.2" aria-label="Studijní text: § 3.2">§ 3.2</a></td><td><a class="lp-session" href="{{ '/files/01lip/cv02.zip' | relative_url }}?v=20261016-pulp332" download="cv02.zip" title="Stáhnout notebook a HTML náhled cvičení 2 (ZIP)" aria-label="Cvičení 2: stáhnout notebook s řešením a HTML náhled v ZIP">C2</a></td></tr>
      <tr class="lp-cancelled"><th scope="row">23. 10.</th><td colspan="4">Výuka zrušena</td></tr>
      <tr><th scope="row">30. 10.</th><td><a class="lp-session" href="{{ '/files/01lip/p5.html' | relative_url }}" download="p5.html" title="Stáhnout prezentaci o simplexové metodě (HTML)" aria-label="Přednáška 5: stáhnout prezentaci o simplexové metodě v HTML">P5</a></td><td class="lp-topics">Simplexové tabulky, pivotování, optimalita, neomezenost a více optimálních řešení.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=chapter.4" aria-label="Studijní text: Kap. 4">Kap. 4</a></td><td><a class="lp-session" href="{{ '/files/01lip/cv03.zip' | relative_url }}?v=20261029-r2" download="cv03.zip" title="Stáhnout notebooky a HTML náhled cvičení 3 včetně zadání domácího úkolu (ZIP)" aria-label="Cvičení 3: stáhnout notebook, řešení, HTML náhled a zadání domácího úkolu v ZIP">C3</a></td></tr>
      <tr><th scope="row">6. 11.</th><td><a class="lp-session" href="{{ '/files/01lip/p6.html' | relative_url }}" download="p6.html" title="Stáhnout prezentaci o metodě velkého M a dvoufázové metodě (HTML)" aria-label="Přednáška 6: stáhnout prezentaci o metodě velkého M a dvoufázové metodě v HTML">P6</a></td><td class="lp-topics">Výchozí přípustná báze, metoda velkého M, dvoufázová metoda, nepřípustnost a nadbytečná omezení.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=chapter.5" aria-label="Studijní text: Kap. 5">Kap. 5</a></td><td><a class="lp-session" href="{{ '/files/01lip/cv04.zip' | relative_url }}?v=20261105" download="cv04.zip" title="Stáhnout zadání, řešení a HTML náhled cvičení 4 (ZIP)" aria-label="Cvičení 4: stáhnout notebook k doplnění, kompletní řešení a HTML náhled v ZIP">C4</a></td></tr>
      <tr><th scope="row">13. 11.</th><td><a class="lp-session" href="{{ '/files/01lip/p7.html' | relative_url }}" download="p7.html" title="Stáhnout prezentaci o degeneraci a pivotovacích pravidlech (HTML)" aria-label="Přednáška 7: stáhnout prezentaci o degeneraci a pivotovacích pravidlech v HTML">P7</a></td><td class="lp-topics">Degenerace a cyklení, pivotovací pravidla, Kleeho–Mintyho příklad, efektivita a shrnutí simplexového algoritmu.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=chapter.6" aria-label="Studijní text: Kap. 6">Kap. 6</a></td><td><span aria-label="Cvičení se nekoná">—</span></td></tr>
      <tr><th scope="row">20. 11.</th><td><span class="lp-session">P8</span></td><td class="lp-topics">Konstrukce duální úlohy, duální proměnné a stínové ceny, slabá a silná dualita.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=section.7.1" aria-label="Studijní text: § 7.1">§ 7.1</a>, <a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=section.7.2" aria-label="Studijní text: § 7.2">§ 7.2</a> (po větu o silné dualitě)</td><td><span aria-label="Cvičení se nekoná">—</span></td></tr>
      <tr><th scope="row">27. 11.</th><td><a class="lp-session" href="{{ '/files/01lip/p9.pdf' | relative_url }}" title="Prezentace o dualitě a duální simplexové metodě (PDF)" aria-label="Přednáška 9: prezentace o dualitě a duální simplexové metodě (PDF)">P9</a></td><td class="lp-topics">Podmínky komplementarity, důkazy silné duality, Farkasovo lemma, stínové ceny a citlivost na pravé strany, duální simplexová metoda.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=subsection.7.2.1" aria-label="Studijní text: § 7.2 od podmínek komplementarity">§ 7.2</a> (od podmínek komplementarity), <a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=chapter.8" aria-label="Studijní text: Kap. 8">Kap. 8</a></td><td><span class="lp-session">C5</span></td></tr>
      <tr><th scope="row">4. 12.</th><td><span class="lp-session">P10</span></td><td class="lp-topics">Formulace dopravního problému jako LP, počáteční bázické přípustné řešení a metoda potenciálů (MODI).</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=chapter.9" aria-label="Studijní text: Kap. 9">Kap. 9</a></td><td><span class="lp-session">C6</span></td></tr>
      <tr><th scope="row">11. 12.</th><td><span class="lp-session">P11</span></td><td class="lp-topics">Maticové hry s nulovým součtem, smíšené strategie, řešení pomocí LP a věta o minimaxu.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=chapter.10" aria-label="Studijní text: Kap. 10">Kap. 10</a></td><td><span class="lp-session">C7</span></td></tr>
      <tr><th scope="row">18. 12.</th><td><span class="lp-session">P12</span></td><td class="lp-topics">Celočíselné programování, LP-relaxace, metoda větví a mezí a Gomoryho řezy.</td><td class="lp-textbook"><a href="{{ '/files/01LIP.pdf' | relative_url }}#nameddest=chapter.11" aria-label="Studijní text: Kap. 11">Kap. 11</a></td><td><span class="lp-session">C8</span></td></tr>
    </tbody>
    <tfoot><tr><th scope="row">Celkem</th><td>12 přednášek</td><td></td><td></td><td>8 cvičení</td></tr></tfoot>
  </table>
  </div>
</section>

Požadavky
======

- Zápočet: Udělen za samostatné vypracování zápočtového projektu a krátkou individuální obhajobu.
  - Účast na cvičení je nepovinná. Samostatný zápočtový test se nekoná.
  - Cílem projektu je sestavit, vyřešit a ověřit model lineárního nebo smíšeného celočíselného programování (LP/MILP). Lze odevzdat komentovaný Jupyter notebook s uloženými výsledky **nebo** stručný PDF dokument a kód či editovatelný výpočetní soubor.
  - Podrobné požadavky stanovují platné pokyny: <a class="btn lp-btn" href="{{ '/files/pokyny.pdf' | relative_url }}?v=20261105" download>Pokyny k vypracování úlohy</a>
  - Deadline odevzdání je **14. 5. 2027**.
- Zkouška: Teoretická a praktická část vybraná z obsahu probraného na přednáškách.
  - Zkouška je realizována písemnou formou -- skládá se ze **2 teoretických** a **1 praktické** otázky z níže dostupného seznamu.
  - Zkoušku lze skládat pouze se získaným zápočtem. 
  - Přihlásit se na zkoušku můžete i bez zápočtu v systému KOS, před skládáním zkoušky je však nutné formálně odevzdat zápočtový program, tj. zaslat přednášejícímu svou práci alespoň 1 den před termínem zkoušky + absolvovat krátkou konzultaci k programu (konzultace lze individuálně domluvit i na den zkouškového termínu).
  - Na termíny zkoušek se přihlašujte v systému KOS.
  - Zkoušku bude možné v omezené kapacitě skládat i během LS / v letním zkouškovém období (pro tuto variantu kontaktujte přednášejícího).
  - <a class="btn lp-btn" href="{{ '/files/otazky.pdf' | relative_url }}" download>Seznam otázek ke zkoušce</a>

Osnova přednášek
======

K předmětu je k dispozici ucelený studijní text.

<a class="btn lp-btn" href="{{ '/files/01LIP.pdf' | relative_url }}" download>Studijní text k předmětu (01LIP.pdf)</a>

<style>
.lp-schedule { max-width: 64rem; margin: 1.5rem 0 2rem; }
.lp-schedule h2 { margin-bottom: 0.35rem; }
.lp-schedule-scroll { overflow-x: auto; }
.lp-schedule table { min-width: 40rem; display: table; width: 100%; table-layout: fixed; margin: 0; font-size: 0.85rem; line-height: 1.35; font-variant-numeric: tabular-nums; border-collapse: collapse; border: 1px solid rgba(127, 127, 127, 0.35); }
.lp-schedule caption { text-align: left; padding: 0 0 0.6rem; font-size: 0.8rem; }
.lp-schedule th, .lp-schedule td { padding: 0.2rem 0.5rem; vertical-align: middle; text-align: center; border: 0; border-bottom: 1px solid rgba(127, 127, 127, 0.25); }
.lp-schedule thead { background: rgba(52, 137, 166, 0.13); border: 0; }
.lp-schedule th:first-child { text-align: left; width: 13%; }
.lp-schedule .lp-topics { width: 42%; text-align: left; }
.lp-schedule .lp-textbook { width: 17%; }
.lp-schedule thead th { vertical-align: top; padding-top: 0.55rem; padding-bottom: 0.55rem; }
.lp-schedule small { display: block; margin-top: 0.15rem; font-size: 0.65rem; font-weight: normal; }
.lp-schedule .lp-time, .lp-schedule .lp-room { white-space: nowrap; }
.lp-schedule tbody th { font-weight: normal; }
.lp-session { display: inline-block; min-width: 2.5em; padding: 0.05rem 0.35rem; border-radius: 0.3rem; background: rgba(52, 137, 166, 0.13); font-weight: 600; }
.lp-schedule .lp-cancelled { background: rgba(190, 100, 45, 0.13); }
.lp-schedule .lp-cancelled th, .lp-schedule .lp-cancelled td { font-weight: 600; }
.lp-schedule tfoot th, .lp-schedule tfoot td { padding-top: 0.55rem; padding-bottom: 0.55rem; font-weight: 600; border-bottom: 0; }
.lp-language-divider { margin: 3rem 0; border: 0; border-top: 2px solid currentColor; opacity: 0.5; }
#english { scroll-margin-top: 5rem; }
.btn.lp-btn { background-color: #9b9b9b; border-color: #9b9b9b; color: #111 !important; }
.btn.lp-btn:hover,
.btn.lp-btn:focus { background-color: #8c8c8c; border-color: #8c8c8c; color: #111 !important; }
html[data-theme="dark"] .btn.lp-btn {
  color: #181818 !important;
}
</style>

1. Formulace úlohy lineárního programování, převody omezení, příklady úloh.
2. Vlastnosti úloh lineárního programování, množina přípustných a optimálních řešení a jejich vlastnosti, geometrie úloh LP.
3. Základní věta LP, grafické řešení úloh LP.
4. Simplexový algoritmus — jednofázová metoda, neomezenost úlohy, více optimálních řešení.
5. Simplexový algoritmus — dvoufázová metoda (technika pomocné báze), M‑úloha.
6. Vlastnosti simplexové metody — degenerace, cyklení, časová náročnost algoritmu.
7. Dualita úloh lineárního programování — formulace duální úlohy, věty o dualitě.
8. Algoritmus duálně‑simplexové metody.
9. Dopravní problém — metoda MODI.
10. Aplikace v teorii her — maticové hry s nulovým součtem, smíšené strategie, min‑max teorém.
11. Algoritmy celočíselného programování — typické úlohy LIP, metoda větví a mezí.
12. Algoritmy celočíselného programování — Gomoryho řezy.

Osnova cvičení
======

1. Formulace lineárního programu a první výpočet.
2. První model v PuLP, čtení výsledků a varianty LP a MILP.
3. Rozhodnutí ano/ne a logické vazby: binární proměnné, nejvýše jedna a právě jedna možnost, podmíněný výběr. Domácí úkol: výrobní model, kontrola řešení a změna kapacity.
4. Maximální tok v síti dep, třídění zásilek a proložení přímky.
5. Dopravní problém a kontrola přepravního plánu.
6. Plánování výroby a zásob ve více obdobích.
7. Celočíselné programování, LP-relaxace a metoda větví a mezí.
8. Tři vzorové projekty: baterie, datová síť a kalibrace.

<hr class="lp-language-divider">

<div lang="en" markdown="1">

# 01YLIP – Linear Programming
{: #english }

*Academic year 2026/27, 2+1, course credit and examination; 3 ECTS credits*

[Official course syllabus: Linear Programming (White Book)](https://bilakniha.cvut.cz/en/predmet8511306.html){:target="_blank" rel="noopener"}

## Requirements

- Course credit: Awarded for an independently completed course project and a short individual oral defense.
  - Exercise attendance is optional. There is no separate course-credit test.
  - The project aims to formulate, solve, and validate a linear or mixed-integer linear programming model (LP/MILP). Submit an annotated Jupyter notebook with saved results **or** a short PDF document together with code or an editable computational file.
  - The current guidelines specify the detailed requirements: <a class="btn lp-btn" href="{{ '/files/pokyny_en.pdf' | relative_url }}?v=20261105" download>Course project guidelines</a>
  - The submission deadline is **14 May 2027**.
- Examination: Theoretical and practical material covered in the lectures.
  - The examination is written and consists of **2 theoretical questions** and **1 practical problem** from the list available below.
  - Course credit is required before taking the examination.
  - You may register for an examination date before your course credit is recorded in KOS. Before taking the examination, however, you must formally submit your course project by sending it to the lecturer at least 1 day before the examination date and attend a short consultation about the project (a consultation on the examination day itself may be arranged individually).
  - Register for examination dates in KOS.
  - A limited number of examination places will also be available during the summer semester / summer examination period (contact the lecturer if you wish to use this option).
  - <a class="btn lp-btn" href="{{ '/files/01LIP-exam-questions-en.pdf' | relative_url }}" download>List of examination questions</a>

## Lecture outline

A complete set of lecture notes is available for the course.

<a class="btn lp-btn" href="{{ '/files/01LIP-en.pdf' | relative_url }}" download>Course lecture notes (01LIP-en.pdf)</a>

1. Formulating linear programming problems, converting constraints, and examples.
2. Properties of linear programming problems: feasible and optimal solution sets, their properties, and the geometry of LP.
3. The fundamental theorem of LP and graphical solution methods.
4. The simplex algorithm — the one-phase method, unboundedness, and multiple optimal solutions.
5. The simplex algorithm — the two-phase method (auxiliary basis technique) and the big-M method.
6. Properties of the simplex method — degeneracy, cycling, and computational complexity.
7. Linear programming duality — formulating the dual problem and duality theorems.
8. The dual simplex algorithm.
9. The transportation problem — the MODI method.
10. Applications to game theory — zero-sum matrix games, mixed strategies, and the minimax theorem.
11. Integer programming algorithms — typical integer programming problems and branch and bound.
12. Integer programming algorithms — Gomory cuts.

## Exercise outline

1. Formulating a linear program and solving a first example.
2. A first model in PuLP, interpreting results and exploring LP and MILP variants.
3. Yes/no decisions and logical constraints: binary variables, at most one and exactly one option, conditional selection. Homework: a production model, solution checks, and a capacity change.
4. Maximum flow in a depot network, parcel sorting and line fitting.
5. The transportation problem and checking a shipment plan.
6. Production and inventory planning over several periods.
7. Integer programming, LP relaxation and branch and bound.
8. Three sample projects: battery operation, a data network and calibration.

</div>
