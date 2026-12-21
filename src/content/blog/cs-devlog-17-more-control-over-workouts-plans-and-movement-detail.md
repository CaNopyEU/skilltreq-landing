---
author: SkillTreq Team
date: '2026-12-21'
description: Tato aktualizace ti dává větší kontrolu při úpravách tréninků a plánů, přidává rychlé rutiny pro rozcvičení a zklidnění po tréninku, rozšiřuje knihovny pohybů a zlepšuje vizualizace detailů pohybů.
has_value_for_reader: true
locale: cs
matches_brand_voice: true
no_fake_urgency: true
no_gamification: true
no_hype_language: true
readingTime: 3 min
slug: devlog-17-more-control-over-workouts-plans-and-movement-detail
tags:
  - funkce
  - technologie
  - trénink
  - analýza-pohybu
  - knihovny
  - devlog
title: 'Devlog #17: Větší kontrola nad tréninky, plány a detaily pohybů'
type: devlog
---

## Co je nového

Teď můžeš opravit zaznamenaný trénink, aniž bys ho musel vytvářet znovu od začátku. Po uložení tréninku můžeš upravit cviky, změnit jejich pořadí a aktualizovat údaje o progresi. Hodí se to, když trénink neproběhl podle původního plánu nebo když jsi cvik zaznamenal nesprávně.

Plány teď mohou zahrnovat několik skupin. To podporuje rutiny, které kombinují různé tréninkové oblasti, a přitom je udrží v jednom plánu a pohledu kalendáře.

Rychlá nabídka akcí teď obsahuje rutiny pro rozcvičení a zklidnění po tréninku. Můžeš je přidat před hlavní část tréninku nebo po ní, aniž bys vytvářel samostatný plán. Tyto rutiny jsou určené pro krátké bloky přípravy a zotavení, které se vejdou do už naplánované jednotky.

Rozšířily se také detaily pohybů. U podporovaných skillů se mohou zobrazit zóny tlaku chodidel, dráha z pohledu shora a postupně mizící stopa tlaku. Tyto pohledy poskytují lepší kontext o tom, kde působí tlak a jak se pohyb mění v jednotlivých fázích.

Přidali jsme tři knihovny pro začátečníky:

- Bruslení
- Inline bruslení
- Snowboarding včetně cvičení na suchu

Zpřísnili jsme také kontroly knihoven. Knihovna vybavení bez požadovaných tagů teď neprojde validací, místo aby byla označena pouze jako položka ke kontrole. To pomáhá udržet data o vybavení konzistentní ještě před jejich použitím v tréninkovém obsahu.

Nakonec jsme opravili problém, při kterém mohl otevřený navigační panel zakrýt zbytek aplikace. Navigační panel teď zůstává v očekávaném rozvržení.

## Proč jsme tyto změny udělali

Tréninkové záznamy jsou užitečné jen tehdy, když odpovídají tomu, co se skutečně stalo. Úprava zaznamenaného tréninku ti umožní opravit pořadí cviků, progresi nebo jejich výběr a zároveň zachovat trénink jako užitečný záznam.

Plány často překračují hranice jednotlivých pohybových skupin. Požadavek na samostatný plán pro každou skupinu ztěžoval organizaci a kontrolu některých rutin. Podpora několika skupin v jednom plánu lépe odpovídá tomu, jak sportovci kombinovaný trénink skutečně plánují.

Rozcvičení a zklidnění po tréninku jsou součástí kompletní jednotky, ale neměly by vyžadovat stejné nastavení jako hlavní trénink. Rychlá nabídka akcí ti tyto rutiny zpřístupní bez další práce s plánováním.

Vizualizace pohybů jsme přidali proto, aby se informace o fázích daly snadněji interpretovat. Časová osa může ukázat, kdy fáze probíhá, ale ne vždy zobrazí, jak se rozkládá kontakt a tlak. Zóny chodidel a dráhy z pohledu shora doplňují prostorový kontext. Jsou vizuální pomůckou, ne náhradou za úsudek trenéra nebo přímý nácvik.

Nové knihovny rozšiřují dostupný tréninkový kontext pro začátečníky. U snowboardingu jsme zahrnuli cvičení na suchu, protože ne každý trénink probíhá na svahu. Sportovci tak mohou související přípravu zaznamenat ve stejném systému.

## Technické detaily

Komponenty fází pohybu jsme přesunuli z oblasti detailu skillu do samostatného modulu fází pohybu. Vizualizace tak mají jasnější hranice a komponenty se budou snáze znovu používat s rozšiřováním dat o fázích.

Práce na fázích pohybu teď zahrnuje samostatné komponenty pro tlakové zóny, dráhy z pohledu shora, časové osy a společné skládání vizualizací. Před úpravou implementace jsme také přidali designové specifikace a mockupy. Pomohlo nám to oddělit vizuální rozhodnutí od změn dat a komponent.

Rozhraní dostalo společný základní prvek karty a jednotné zobrazení nadpisů typu overline. Stávající obrazovky jsme upravili tak, aby tyto vzory používaly, a pro budoucí práci jsme zdokumentovali designová pravidla. Cílem je omezit drobné vizuální rozdíly mezi pohledy tréninku, plánování a knihoven.

Úprava tréninku používá samostatné řízení stavu pro seznam upravených cviků a hodnoty progrese. Neuložené změny tak zůstávají oddělené od uloženého tréninku, dokud aktualizaci nepotvrdíš.

Spolu s novým obsahem o bruslení jsme aktualizovali pokyny pro tvorbu knihoven a reference k validaci. Požadavky na tagy vybavení se teď berou jako validační pravidla, takže chybějící povinná data jsou v procesu tvorby obsahu vidět dříve.

## Co bude dál

Pokračujeme v práci na beta roadmapě pro tvorbu tréninkových plánů, kalendář, statistiky aktivit a osobní rekordy. Další prioritou je zlepšit propojení plánovaných tréninků s dokončenými jednotkami, abys mohl procházet historii tréninku bez duplicitních informací.
