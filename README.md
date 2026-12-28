# Projekt-Vymena-termostatu-kotle
(zpracoval: Gabriel Šmída)
## Poděkování:
  - Děkuji taťkovy za udělení úkolu a za dodání informace k jeho vykonání a zkontrolování.

## Zdroje a nástroje
  - Info od taťky
  - Schéma zapojení z návodu od nového termostatu
  - Google Gemini

## Cíl/Zadaní:
  - Úkol od otce výměnit termostat od kotle

## Diagnostika
   - Termostat po zahřátí termostatu na nastavenou teplotu pro sepnutí nedošlo k sepnutí kontaktu a nedošlo k rozběhu oběhového čerpadla. Ověření napájecího napětí které potvrzuje že termostat není odpojen a je pod proudem. Odpojení termostatu od el. sítě.

## Dočasné řešení:
   - Aby se mohlo i přes to že je termostat rozbytý tak jsem nejdříve dostal za úkol vyrobyt a instalovat spínač pro obejití termostatu pro schopnost zapnutí oběhového čerpadla.
   - Přemostění spínacího kontaktu termostatu.
  - Obvod se skládal ze spínače na který byly naletovány dve drátky k propojení svorek zapojení termostatu aby bylo umožněno manuální sepnutí. Toto obejití bylo později při výměně odstraněno.

## Výměna
   - 1, Odpojení od proudu
   - 2, Sundání starého termostatu z potrubí
   - 3, Rozebrání krytů starého i nového termostatu
   - 4, Změření starého termostatu zdali je pod proudem
   - 5, Odmontování drátů starého termostatu
   - 6, Zapojení drátů dle schématu (obvod se při dosáhnutí teploty buďto sepne nebo rozepne, vtomto případě sepne) do nového termostatu
   - 7, Namontování krytu 
   - 8, Zkouška zdali termostat funguje nastavením nižší teploty aby se sepnul zdali se sepne a spustí čerpadlo
   - 9, Očištění potrubí (pravděpodobně nenutný krok)
   - 10, Nanesení termální pasty na termální čidlo
   - 11, Upevnení na potrubí
   - 12, Úklid 

# Bezpečnost:
   - před výměnou termostatu musí dojít k odpojení termostatu od el. proudu, tohoto šlo docílit několika způsoby: odpojení ze zásuvky, vypnutím jističe okrohu, nebo vypnitím Hlavního jističe.
   - V mém případě jelikož v době výměny jsem nevěděl že lze odpojit a dům má starou instalaci která ještě nění v rozvaděči plně popsaná jsem před začátken výměny odpojil Hl. jistič.
   - Po sundání krytu je před manipulací s kabely a svorkami důležité změřením multimetrem ověřit zdali je zařízení opravdu odpojeno proudu.

## Termostat
- Jedná se o termostat CTHP90W značky CONCEPT 
  -(sice je pod jiným názvem ale je stejný) vzhled : https://www.youtube.com/watch?v=8_7-8-RM_74
  - Je to mechanický termostat o rozsahu 0–90 °C.
  - montáž je příložná se zakrytou regulací
  - Termostat drží třídu krytí IP20
###Princip mechanického termostatu
Teplota se snímá dotykem z povrchu pomocí kapilárního čidla; mechanická expanze ovládá přepínací kontakt bez potřeby externího napájení pro vlastní regulaci.
###Princip kapilárního čidla.
  - Základem je kapilární tlak který vzniká zakřivením povrchu kapaliny v úzké trubici.
- Schéma zapojení :
- <img width="4160" height="3120" alt="termostat rozměry" src="https://github.com/user-attachments/assets/5bceb2e9-3bb0-4350-848f-d1583e6b4474" />
- <img width="4160" height="3120" alt="termostat foto" src="https://github.com/user-attachments/assets/c7e1a263-efb8-454d-83e2-b8742f11a397" />
- <img width="4160" height="3120" alt="termostat schema" src="https://github.com/user-attachments/assets/cde11ad4-3ea1-4e05-aa5d-b9990b20092d" />
  - Svorka C – připojení fáze
  - Svorka 1 – normálně otevřený kontakt
  - Svorka 2 – normálně zavřený kontakt
  - Zemnící svorka – připojení ochranného uzemnění

## Citace:
  - zapojení(v mém přídě jen termostat) https://www.youtube.com/watch?v=ZVEAs4xFprg
  - vzhled https://www.youtube.com/watch?v=8_7-8-RM_74
  - (odkaz na pdf Návodu na použití od výrobce jedná se o lehce jiný termostat ale zapojení je stejné)(v návodu THP90W a zapojovaný byl CTHP90W) https://www.kotelrychle.cz/user/related_files/concept_cthp90_n__vodkpou__it__a__dr__b___multi.pdf 
