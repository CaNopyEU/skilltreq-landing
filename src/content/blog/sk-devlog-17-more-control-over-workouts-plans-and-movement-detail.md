---
author: SkillTreq Team
date: '2026-12-21'
description: Táto aktualizácia ti dáva väčšiu kontrolu pri úpravách tréningov a plánov, pridáva rýchle rozcvičky a záverečné rutiny, rozširuje knižnice pohybov a zlepšuje vizuálne zobrazenie detailov pohybu.
has_value_for_reader: true
locale: sk
matches_brand_voice: true
no_fake_urgency: true
no_gamification: true
no_hype_language: true
readingTime: 3 min
slug: devlog-17-more-control-over-workouts-plans-and-movement-detail
tags:
  - funkcie
  - technológie
  - tréning
  - analýza-pohybu
  - knižnice
  - devlog
title: 'Devlog #17: Väčšia kontrola nad tréningami, plánmi a detailmi pohybu'
type: devlog
---

## Čo je nové

Teraz môžeš opraviť zaznamenaný tréning bez toho, aby si ho musel vytvárať od začiatku. Po uložení session môžeš upraviť cviky, zmeniť ich poradie a aktualizovať údaje o progresii. Je to užitočné vtedy, keď session neprebehla podľa pôvodného plánu alebo keď si cvik zaznamenal nesprávne.

Plány teraz môžu zahŕňať viacero skupín. To podporuje rutiny, ktoré kombinujú rôzne tréningové oblasti, pričom ich stále udržíš v jednom pláne a kalendári.

Menu rýchlych akcií teraz obsahuje rutiny na rozcvičku a záverečné uvoľnenie. Môžeš ich pridať pred hlavný tréning a po ňom bez vytvárania samostatného plánu. Tieto rutiny sú určené na krátku prípravu a regeneráciu, ktoré sa zmestia do existujúcej session.

Rozšírili sa aj detaily pohybu. Podporované skills môžu zobrazovať zóny tlaku chodidiel, dráhu z pohľadu zhora a postupne miznúcu stopu tlaku. Tieto zobrazenia poskytujú lepší kontext o tom, kde pôsobí tlak a ako sa pohyb mení v jednotlivých fázach.

Pridali sme tri knižnice pre začiatočníkov:

- Korčuľovanie na ľade
- Inline korčuľovanie
- Snowboarding vrátane dryland drillov

Sprísnili sa aj kontroly knižníc. Knižnica vybavenia bez požadovaných tagov teraz neprejde validáciou namiesto toho, aby bola označená ako položka na kontrolu. Pomáha to udržiavať údaje o vybavení konzistentné ešte predtým, než sa dostanú do tréningového obsahu.

Nakoniec sme opravili problém, pri ktorom mohol otvorený navigačný panel vyprázdniť zvyšok aplikácie. Navigačný panel teraz zostáva v očakávanom layoute.

## Prečo sme tieto zmeny urobili

Tréningové záznamy sú užitočné iba vtedy, keď odrážajú to, čo sa skutočne stalo. Úprava zaznamenaného tréningu ti umožní opraviť poradie, progresiu alebo výber cvikov a zároveň zachovať session ako užitočný záznam.

Tréningové plány často prekračujú hranice jednotlivých pohybových skupín. Požiadavka na samostatný plán pre každú skupinu sťažovala organizáciu a kontrolu niektorých rutín. Podpora viacerých skupín v jednom pláne lepšie zodpovedá tomu, ako športovci štruktúrujú kombinovaný tréning.

Rozcvička a záverečné uvoľnenie sú súčasťou kompletnej session, no nemali by vyžadovať rovnaké nastavenie ako hlavný tréning. Menu rýchlych akcií udržiava tieto rutiny dostupné bez ďalšej réžie pri plánovaní.

Vizuálne zobrazenia pohybu sme pridali preto, aby sa informácie o fázach dali ľahšie interpretovať. Timeline môže ukázať, kedy fáza nastáva, ale nie vždy zobrazí, ako sa rozkladá kontakt a tlak. Zóny chodidiel a dráhy z pohľadu zhora pridávajú priestorový kontext. Sú to vizuálne pomôcky, nie náhrada odborného koučingu ani priameho nácviku.

Nové knižnice rozširujú dostupný tréningový kontext pre začiatočníkov. Pri snowboardingu sme zaradili dryland drilly, pretože nie každá session prebieha na svahu. Športovci tak môžu v rovnakom systéme zaznamenávať aj súvisiacu prípravu.

## Technické detaily

Komponenty fáz pohybu sme presunuli z oblasti detailu skillu do samostatného modulu fáz pohybu. Vizuálne prvky tak majú jasnejšie oddelenie a komponenty sa dajú jednoduchšie opätovne použiť pri rozširovaní údajov o fázach.

Práca s fázami pohybu teraz zahŕňa samostatné komponenty pre tlakové zóny, dráhy z pohľadu zhora, timelines a zdieľanú vizuálnu kompozíciu. Pred dolaďovaním implementácie sme tiež pridali dizajnové špecifikácie a mockupy. Pomohlo to oddeliť vizuálne rozhodnutia od zmien údajov a komponentov.

Rozhranie dostalo zdieľaný card primitive a konzistentné štýlovanie overline textu. Existujúce obrazovky sme aktualizovali tak, aby tieto vzory používali, a pravidlá dizajnu sme zdokumentovali pre ďalšiu prácu. Cieľom je znížiť malé vizuálne rozdiely medzi zobrazeniami tréningu, plánovania a knižníc.

Úprava tréningu používa samostatnú správu stavu pre upravený zoznam cvikov a hodnoty progresie. Neukončené zmeny tak zostávajú oddelené od uloženého tréningu až do potvrdenia aktualizácie.

Pokyny pre tvorbu knižníc a referencie k validácii sme aktualizovali spolu s novým obsahom o korčuľovaní. Požiadavky na tagy vybavenia sa teraz spracúvajú ako validačné pravidlá, vďaka čomu sú chýbajúce povinné údaje viditeľné skôr v procese tvorby obsahu.

## Čo bude nasledovať

Pokračujeme v práci na beta roadmap pre tvorbu tréningových plánov, kalendár, štatistiky aktivít a osobné rekordy. Ďalším zameraním je zlepšenie prepojenia plánovaného tréningu s dokončenými sessions, aby si mohol kontrolovať tréningovú históriu bez duplikovania informácií.
