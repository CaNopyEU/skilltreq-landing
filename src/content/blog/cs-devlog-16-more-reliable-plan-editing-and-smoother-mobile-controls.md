---
author: SkillTreq Team
date: '2026-12-07'
description: Tato aktualizace usnadňuje úpravu plánů, zlepšuje chování mobilních panelů a udržuje konzistentní data o pokroku a dodržování plánu.
has_value_for_reader: true
locale: cs
matches_brand_voice: true
no_fake_urgency: true
no_gamification: true
no_hype_language: true
readingTime: 4 min
slug: devlog-16-more-reliable-plan-editing-and-smoother-mobile-controls
tags:
  - funkce
  - technické
  - tréninkové-plány
  - mobilní
  - přístupnost
  - pokrok
  - devlog
title: 'Devlog #16: Spolehlivější úpravy plánů a plynulejší ovládání na mobilu'
type: devlog
---

## Co je nového

Teď můžeš v tréninkovém plánu nahradit jeden cvik, aniž bys musel celý den plánu vytvářet znovu. Plan builder zachová existující pozici i její nastavení a umožní ti vybrat jiný cvik. Hodí se to, když aktuální vybavení, regenerace nebo zaměření tréninku neumožňuje původní cvik.

Ovládání mobilní navigace je také jednodušší:

- Mobilní panel můžeš zavřít tažením dolů.
- Otevření sheetu nebo panelu už nezpůsobuje konfliktní zamykání scrollování.
- Když se otevře poznámka k tréninku nebo panel s důvodem přeskočení, fokus zůstane na daném panelu.
- Chování překryvných panelů je při přechodu mezi nimi konzistentnější.

Akce týkající se pokroku teď v celé knihovně skillů používají jednu jasnou definici dokončení. Funkce undo také před použitím ověří, jestli se základní revize pokroku změnila. Snižuje se tak riziko, že omylem vrátíš novější akci.

Výpočty dodržování plánu teď respektují zvolený limit statistik. Tréninky mimo tento rozsah už neovlivňují čitatel výpočtu dodržování plánu.

## Proč jsme tyto změny udělali

Tréninkové plány se mění podle toho, jak se mění tvoje okolnosti. Některý cvik nemusí být dostupný, může být pro konkrétní den příliš náročný nebo už nemusí odpovídat aktuální progresi. Vytvářet kvůli jedné náhradě celý plán znovu znamená zbytečnou práci a může vést k chybám. Nahrazení cviku přímo na jeho místě zachová zbytek plánu beze změny.

Ovládání na mobilu musí podporovat soustředěný trénink, ne ho přerušovat. Sheety a panely používáš pro poznámky, navigaci a rozhodování během tréninku. Když panel nejde zavřít gestem, které očekáváš, nebo se stránka za ním nečekaně posouvá, rozhraní se během tréninku používá hůř.

Totéž platí pro chování z hlediska přístupnosti. Když se otevře překryvný panel, fokus by se měl přesunout přímo na něj. Neměl by přeskočit rovnou na náhodné textové pole. Uživatelé klávesnice a asistivních technologií tak získají jasný výchozí bod a stále mohou postupně projít ovládací prvky panelu.

Znovu jsme se také podívali na to, jak definujeme pokrok a data plánů. Položka v knihovně by měla mít stejný význam „dokončeno“ bez ohledu na to, kde se zobrazí. Undo by se mělo vztahovat ke konkrétní změně, ne pouze k tomu, jestli aktuální hodnota vypadá povědomě. Tyto rozdíly jsou důležité, když několik akcí proběhne krátce po sobě.

U dodržování plánu je součástí výpočtu také sledované období. Kdybychom započítávali aktivitu mimo zvolený limit, výsledek by vypadal úplnější, než odpovídají podkladová data. Výpočet teď udržuje obě strany metriky ve stejných časových hranicích.

## Technické detaily

Pomocné funkce pro undo v detailu skillu jsme přesunuli do samostatného composable. Odděluje to zpracování akcí od stavu undo a usnadňuje testování tohoto chování. Před spuštěním cesty s dvojitým kliknutím v posledním kroku také ukládáme snapshot pokroku. Rychlé opakované gesto tak nemůže ztratit stav potřebný pro správné undo.

Zamykání scrollování dokumentu teď spravuje jediný vlastník s počítáním referencí. Více překryvných panelů může požádat o uzamčení, aniž by jedna komponenta příliš brzy uvolnila zámek jiné komponenty. Řeší to skupinu mobilních problémů, při kterých se stránka mohla začít posouvat, i když byl panel stále otevřený.

Data tréninkových sekcí plánu teď používají jeden zápis automatického důvodu přeskočení napříč klientem, serverem i testy. Sdílená terminologie omezuje podmíněné zpracování a usnadňuje interpretaci uložených stavů tréninků.

Zpřísnili jsme také ochranná pravidla repozitáře a práci se závislostmi. Pravidla pro odmítnutí oprávnění se teď sledují společně s nastavením projektu a vybrané závislosti jsou připnuté na auditované verze. Tyto změny nemění průběh tréninku, ale usnadňují kontrolu budoucích úprav a omezují zbytečné rozdíly mezi prostředími.

## Co bude dál

Naším dalším zaměřením zůstává beta roadmapa: pokračujeme v práci na kalendáři tréninkových plánů, souhrnech aktivit a osobních rekordech. I v těchto oblastech budeme postupovat stejně: nejdřív definujeme hranice dat a potom jim jasně přizpůsobíme rozhraní.
