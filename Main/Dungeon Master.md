# Dungeon Master

[Mission]()

Dungeon master - Jednostka w grze tworząca oraz zarządzająca lochami. Ma za zadanie nie pozwolić graczom na zdobycie skarbu leżącego na jego końcu / ucieczke z niego

DM posiada do dyspozycji talie kart z której tworzy swój deck do rozgrywki. Do rozgrywki może wybrać

| Typ karty  | Ilość   | W tali z powtórkami |
| ---------- | ------- | ------------------- |
| Potwory    | 20 - 40 | 20                  |
| Teren      | 10 - 30 | 20                  |
| Ulepszenia | 20 - 30 | 20                  |
| Ułatwienia | 5 - 10  | 5                   |
| Bossy      | 3       | 1                   |
| Unikaty    | 3       | 1                   |

[Budowanie dangeonu]()

# CARDS

Dungeon master posiada do dyspozycji:

[Monster]()

[Floor]()

[Upgrade]()

[Holdback]()

[Boss]()

[Unique]()

# Monster

Monster card - jest to base card zawiera zestaw potwora oraz poczmieszczenia w którym znajduje się potwór.

Samo pomieszczenie jest generowane losowo przy utworzeniu dangeonu

Pomieszczenie zmienia się po ulepszeniu go kartą podłoża ([Floor](Floor%2051e485e541394dc4bf73cecf5f43cfa3.md))

Statystyki karty potwora:

| Statystyka  | Opis                                                          |
| ----------- | ------------------------------------------------------------- |
| Name        | Nazwa postaci                                                 |
| Race        | Wynikają z niej bonusy (co innego niż rasa bochatera)         |
| Description | Umiejscowienie w lore                                         |
| Default     | HP, DEF, RESIT, ATC                                           |
| Typ         | Mele, Mid, Range, All                                         |
| Projectile  | Fist, sword, bullet, laser, effect, shield, rush, heal, guard |
| Weaknes     | Typ ataków na który postać jest podatna                       |
| Skills      | Możliwa specjalna umiejętność, atak,                          |
| Loot        | Możliwy loot z karty                                          |
| Mission     | Możliwe pasujące misje do karty                               |

# Upgrade

Upgrade card - karta ulepszenia wpływa bezpośrednio na potwory zwiekszając im statystki lub zmieniając je w konkretny sposób

Karta powinna zawierać

| Name                |                                                                                                                                                                                    |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lore                |                                                                                                                                                                                    |
| Upgrade description | Opis ulepszenia np. zmiana żywiołu. Przemnożenie przeciwników, przyśpieszenie itp                                                                                                  |
| Wpływ na loot       | Ułatwiając sobie rozgrykwę musimy jednak coś pomóc graczowi więc każde ulepszenie będzie miało bezpośredni wpływ na loot dobrze by było jakby było to jakoś powiązane z samą kartą |
| mission             | Misje pasujące do karty                                                                                                                                                            |
| Moc                 | Moc karty, potrzebna w ewaluacji tieru                                                                                                                                             |

Pomysły nieopisane

-   Loot nulification

# Holdback

Holdback card - karta revesu, służy ona do bezpośredniego ułatwienia graczowi rozgrywki w zamian za bonusy dla DM

możliwe bonusy dla DM

-   Wymiana misji dla danego pomieszczenia
-   Możliwość dobrania karty / kart

Co powinna zawierać:

| Statistic            | Description                                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------------------------- |
| Name                 |                                                                                                               |
| Lore                 |                                                                                                               |
| Holdback description |                                                                                                               |
| Bonus                | Bonus który otrzymuje DM po jej użyciu, dobrze by było jakby nie wpływał na kartę pomieszczenia ulepszając ją |
| Mission              | Misja związana z                                                                                              |
| Moc                  | Moc karty, potrzebna w ewaluacji tieru                                                                        |

# Floor

Floor card - karta zmieniająca typ pomieszczenia, defaultowo jest to typ normalny nie dający żadnych specyficznych osłabień ani wzmocnien do znajdujących się w niej potworach.

Dungeon master powinien mieć pogląd na rozgrywkę w dungeonie i poprzez analizowanie sytuacji powinien móc dobierać odpowiednie typy pomieszczeń by działać efektywniej na przeciwników.

Karta podłoża zwiera

| Statystyka   | Opis                                                                  |
| ------------ | --------------------------------------------------------------------- |
| Name         |                                                                       |
| Localisation | Umiejscowienie na mapie w lore                                        |
| Visuals      | Wygląd na jaki zmienia sie poziom oraz potwory                        |
| Element      | Jeden z wielu żywiołów który jest przyznawany pomieszczeniu (potwory) |
| Weaknes      | Jakie karta zyskuje wrażliwości na żywioły (potwory)                  |
| Boost        | Jakie karta zyskuje bonusy przeciwko żywiołom                         |
| Loot changes | Położenie tej karty wpływa na żywioł lootu                            |
| Mission      | Możliwe pasujące missje do karty                                      |
| Moc          | Moc karty, potrzebna w ewaluacji tieru                                |

# Boss

Ostateczna karta nad którą podczas rozgrywki przejmuje władzę DM, można powiedzieć że jest to jego inkarnacja którą może sterować poprzez rdzeń

(uwzględnić to w projekcie graficznym że każdy boss posiada rdzeń lochu, każdy temat powinien mieć indywidualny styl rdzenia), możemy też uznac że jest on słabym jego pkt ale nie wiem jak to zrealizować w gierce 2D

Typowy boss posiada fazy. Możemy uzależnić ilość faz od ilości przeciwników np ale nie musimy. Może to także być w postaci super bonusu za misje.

Misje bezpośrednio wpływają na bossa pomagając mu zyskiwac, umiejętności, efekty itp

Karta bosa powina zawierać

| Statistic          | Description                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name               |                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Lore               |                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Type               | Range, Mele, itp.                                                                                                                                                                                                                                                                                                                                                                                                    |
| Posiible skillset  |                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Possible element   |                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Possible summoners |                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Possible traps     |                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Possible faze      | Bossy zazwyczaj mają fazy podczas których zmienia, zwiększa im się zestaw umiejętności ich odblokowanie będzie specjalną nagrodą za pokonywanie graczy. Ponieważ chcemy żeby każdy gracz miał możliwość zagrania do końca. Prawdopodobnie możemy dać możliwość wskrzeszenia gracza właśnie w zamian za wzmocnienie bossa nie musi być to konkretnie otrzymanie fazy ale np danie mu dużej ilości pkt czy coś takiego |
| Weakness           | Weaknes będzie wynikał także z tego co wybrano przez gracza, boss moze mieć także swoje standardowe słabości oraz wzmocnienia                                                                                                                                                                                                                                                                                        |
|                    |                                                                                                                                                                                                                                                                                                                                                                                                                      |

Poprzez zdobywanie pkt za misje będziemy mogli w ostatniej turze spersonalizować naszego bossa poprzez dobranie mu rzeczy oznaczonych “possible”

Główne statystyki takie jak HP, ATK, Health, itp. będą zależne od statystyk graczów. Będą wiliczane na koniec by nie było tak że loot był bardzo słaby i nie dało się pokonać bosa. Albo że był za dobry i było za łatwo

# Unique

Unique card - karty te mogą dotyczyć każdej oprócz bossa, ponieważ ona sama w sobie jest unikatowa. Każdy temat może posiadać ich ograniczoną ilość oraz prawdopodobnie nie może być więcej niż jednej unikatowej karty niż jedna dla danego typu.

Tu już jest pole do zabawy ale musi być ona jedną z typów i zawierać właśnie odpowidni do niej opis i specjalne misje które przez to że karta jest unikatowa są trudniejsze
