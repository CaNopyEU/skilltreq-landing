---
author: SkillTreq Team
date: '2026-12-07'
description: Táto aktualizácia zjednodušuje úpravu plánov, zlepšuje správanie mobilných panelov a udržiava konzistentné údaje o progrese a dodržiavaní plánu.
has_value_for_reader: true
locale: sk
matches_brand_voice: true
no_fake_urgency: true
no_gamification: true
no_hype_language: true
readingTime: 4 min
slug: devlog-16-more-reliable-plan-editing-and-smoother-mobile-controls
tags:
  - funkcie
  - technológie
  - tréningové-plány
  - mobil
  - prístupnosť
  - progres
  - devlog
title: 'Devlog #16: Spoľahlivejšia úprava plánov a plynulejšie ovládanie na mobile'
type: devlog
---

## Čo je nové pre teba

Teraz môžeš v tréningovom pláne nahradiť cvik bez toho, aby si musel vytvárať celý tréningový deň nanovo. Tvorca plánu zachová existujúcu pozíciu aj jej nastavenia a umožní ti vybrať iný cvik. Hodí sa to vtedy, keď sa daný cvik nehodí k tvojmu aktuálnemu vybaveniu, regenerácii alebo zameraniu tréningu.

Ovládanie na mobile je tiež jednoduchšie:

- Mobilný panel môžeš zavrieť potiahnutím nadol.
- Otvorenie sheetu alebo panela už nespôsobuje konflikty medzi zámkami posúvania.
- Keď sa otvorí poznámka k tréningu alebo panel s dôvodom vynechania, fokus zostane na danom paneli.
- Správanie prekrytí je konzistentnejšie pri prechode medzi panelmi.

Akcie súvisiace s progresom teraz používajú jednu jasnú definíciu dokončenia v celej knižnici skillov. Funkcia Späť tiež pred použitím overí, či sa základná revízia progresu zmenila. Znižuje to riziko, že omylom vrátiš novšiu akciu.

Výpočty dodržiavania plánu teraz rešpektujú vybraný limit štatistík. Tréningy mimo tohto rozsahu už neovplyvňujú čitateľa výpočtu dodržiavania plánu.

## Prečo sme tieto zmeny urobili

Tréningové plány sa menia spolu s tvojimi okolnosťami. Cvik nemusí byť dostupný, môže byť v konkrétny deň príliš náročný alebo už nemusí zodpovedať aktuálnej progresii. Vytvárať celý plán nanovo len kvôli jednej náhrade znamená zbytočnú prácu a môže viesť k chybám. Nahradenie cviku priamo na jeho mieste zachová zvyšok plánu.

Mobilné ovládanie má podporovať sústredený tréning, nie ho prerušovať. Sheety a panely používaš na poznámky, navigáciu a rozhodnutia počas tréningu. Ak panel nejde zavrieť gestom, ktoré očakávaš, alebo sa stránka pod ním nečakane posúva, rozhranie sa počas tréningu používa ťažšie.

To isté platí pre prístupnosť. Keď sa otvorí prekrytie, fokus by sa mal presunúť priamo na panel. Nemal by skočiť na náhodné textové pole. Používatelia klávesnice a asistívnych technológií tak dostanú jasný východiskový bod a stále môžu postupne prechádzať ovládacími prvkami panela.

Preskúmali sme aj to, ako definujeme progres a údaje o pláne. Položka v knižnici by mala mať rovnaký význam slova „hotové“ bez ohľadu na to, kde sa zobrazí. Funkcia Späť by sa mala vzťahovať na konkrétnu zmenu, nielen na to, či aktuálna hodnota vyzerá povedome. Tieto rozdiely sú dôležité, keď sa niekoľko akcií vykoná v krátkom čase.

Pri dodržiavaní plánu je časové okno súčasťou výpočtu. Započítanie aktivity mimo vybraného limitu by spôsobilo, že výsledok bude vyzerať úplnejší, než umožňujú zdrojové údaje. Výpočet teraz udržiava obe strany tejto metriky v rámci rovnakej časovej hranice.

## Technické detaily

Pomocné funkcie pre vrátenie zmien v detaile skillu sme presunuli do samostatného composable. Akcie sú tak oddelené od stavu funkcie Späť a správanie sa jednoduchšie testuje. Pred spustením vetvy s dvojklikom pri poslednom kroku tiež ukladáme snapshot progresu. Rýchle opakované gesto tak nemôže stratiť stav potrebný na správne vrátenie zmeny.

Zámok posúvania dokumentu má teraz jedného vlastníka s počítaním referencií. Viaceré prekrytia môžu požiadať o zámok bez toho, aby jeden komponent príliš skoro uvoľnil zámok iného komponentu. Rieši to skupinu mobilných problémov, pri ktorých sa stránka mohla začať posúvať, hoci panel bol stále otvorený.

Údaje o tréningových jednotkách v pláne teraz používajú jeden názov pre automatický dôvod vynechania v klientovi, na serveri aj v testoch. Zdieľaná terminológia obmedzuje potrebu podmienok a uľahčuje interpretáciu uložených stavov tréningov.

Posilnili sme aj ochranné pravidlá repozitára a prácu so závislosťami. Pravidlá odmietnutia oprávnení sa teraz sledujú spolu s nastaveniami projektu a vybrané závislosti sú pripnuté na auditované verzie. Tieto zmeny nemenia spôsob tréningu, ale uľahčujú kontrolu budúcich úprav a znižujú zbytočné rozdiely medzi prostrediami.

## Čo bude ďalej

Našou ďalšou prioritou zostáva beta roadmapa: pokračujeme na kalendári tréningových plánov, súhrnoch aktivity a osobných rekordoch. Aj v týchto oblastiach najprv určíme hranice údajov a potom rozhranie nastavíme tak, aby ich jasne odrážalo.
