# Ultimate Pixel Kombat

**Autore:** Diana Dorogova 11.6       
**Žanrs:** 2D arkādes cīņas spēle       
**Iedvesmas spēle:** [Ultimate Mortal Kombat 3](https://www.retrogames.cz/play_604-Genesis.php)

## A. Nosaukums un spēles ideja

*Ultimate Pixel Kombat* ir vienkāršota 2D cīņas spēle, kuru plānots izstrādāt C++ valodā. Spēlētājs kontrolē vienu tēlu un cīnās pret datora vadītu pretinieku vienā nelielā arēnā. Galvenais uzdevums ir izvairīties no pretinieka uzbrukumiem un samazināt tā veselības punktus līdz nullei, izmantojot divus vienkāršus uzbrukumus. Spēle būs paredzēta spēlētājiem, kuriem patīk īsas, dinamiskas retro stila spēles.

No *Ultimate Mortal Kombat 3* tiks saglabāta divu tēlu cīņa, veselības joslas, taimeris un arkādes stils. Oriģinālās spēles daudzie tēli, sarežģītās kombinācijas, īpašie paņēmieni un dažādie līmeņi tiks vienkāršoti līdz vienai arēnai, diviem tēliem un dažām pamatdarbībām.

## B. Mērķis, noteikumi un spēles cikls

### Spēles mērķis

Spēlētājam jāuzvar viens pretinieks, samazinot tā veselību līdz `0`. Spēles sākumā abiem tēliem ir `100` veselības punkti, bet cīņas laiks ir `60` sekundes.

- Par veiksmīgu vieglo uzbrukumu pretiniekam tiek atņemti `10` veselības punkti.
- Par veiksmīgu spēcīgo uzbrukumu pretiniekam tiek atņemti `20` veselības punkti.
- Ja pretinieka veselība sasniedz `0`, spēlētājs uzvar.
- Ja spēlētāja veselība sasniedz `0` vai taimeris beidzas, spēlētājs zaudē.

Ja laiks beidzas, uzvar tēls ar vairāk veselības punktiem. Ja abiem tēliem ir vienāds veselības punktu skaits, cīņa beidzas neizšķirti.

### Tipisks spēles cikls

1. Spēlētājs nospiež `ENTER`, lai sāktu cīņu.
2. Spēlētājs pārvietojas pa arēnu un tuvojas pretiniekam.
3. Spēlētājs izmanto vieglo vai spēcīgo uzbrukumu.
4. Pretinieks pārvietojas un periodiski veic vienkāršu uzbrukumu.
5. Cīņa beidzas, kad kādam tēlam veselība sasniedz `0` vai beidzas laiks; spēlētājs var sākt jaunu mēģinājumu.

## C. Vadība

| Darbība | Taustiņš | Rezultāts |
|---|---|---|
| Pārvietoties pa kreisi | `A` | Tēls pārvietojas pa kreisi |
| Pārvietoties pa labi | `D` | Tēls pārvietojas pa labi |
| Viegls uzbrukums | `J` | Tēls veic ātru uzbrukumu |
| Spēcīgs uzbrukums | `K` | Tēls veic lēnāku, spēcīgāku uzbrukumu |
| Sākt / atkārtot spēli | `ENTER` | Sāk jaunu cīņu vai atkārtotu mēģinājumu |

## D. Spēles objekti un mehānikas

### Spēles objekti

| Objekts | Uzdevums | Uzvedība un mijiedarbība |
|---|---|---|
| Spēlētāja tēls | Spēlētāja kontrolētais cīnītājs | Pārvietojas ar `A` un `D`, uzbrūk ar `J` un `K` |
| Datora pretinieks | Spēles pretinieks | Pārvietojas spēlētāja virzienā un reizēm uzbrūk |
| Veselības josla | Parāda tēla atlikušo veselību | Samazinās, kad tēls saņem veiksmīgu uzbrukumu |
| Taimeris | Ierobežo cīņas ilgumu | Skaita laiku no `60` līdz `0` |
| Cīņas arēna | Spēles laukums | Ierobežo tēlu kustību, lai tie neizietu ārpus ekrāna |

### Galvenās mehānikas

1. Pārvietošanās pa kreisi un pa labi.
2. Viegls un spēcīgs uzbrukums.
3. Pretinieka vienkārša kustība un uzbrukums.
4. Veselības punktu un taimera uzskaite.
5. Uzvara, zaudējums un spēles atkārtošana.

### Sadursmes piemērs

Ja spēlētājs nospiež `J` un pretinieks atrodas uzbrukuma attālumā, spēle pārbauda, vai tēlu hitbox zonas pārklājas. Ja tās pārklājas un pretinieks nav uzbrukuma aizsardzības stāvoklī, pretinieka veselība samazinās par `10` punktiem. Ja pretinieks atrodas pārāk tālu, uzbrukums netrāpa un veselība nemainās.

## E. Spēles ekrāna makets

![Ultimate Pixel Kombat ekrāna makets ar diviem tēliem, veselības joslām, taimeri un retro arēnu](https://playminigames.ru/content/gameimagecontent/gen_UltimateMlK3_7d80f3db9d72410788ee58ee2a83e2de.png)

## F. Īss tehniskais plāns C++

Spēli plānots izstrādāt **C++** valodā. Grafikas rīku un bibliotēku izvēle tiks precizēta C++ stundās.

### Plānotie mainīgie

| Mainīgais | Datu tips | Uzdevums |
|---|---|---|
| `playerHealth` | `int` | Spēlētāja veselības punktu skaits |
| `enemyHealth` | `int` | Pretinieka veselības punktu skaits |
| `timer` | `int` | Atlikušais cīņas laiks sekundēs |
| `playerX` | `float` | Spēlētāja tēla horizontālā pozīcija |
| `gameState` | `bool` | Norāda, vai cīņa vēl turpinās |

### Pseidokods: vieglā uzbrukuma pārbaude

```text
if player presses J:
if enemy is within attack range:
enemyHealth = enemyHealth - 10
if enemyHealth <= 0:
gameState = false
```

Šī loģika pārbauda, vai spēlētājs ir veicis vieglo uzbrukumu un vai pretinieks atrodas pietiekami tuvu. Ja uzbrukums trāpa, pretinieka veselība samazinās. Ja veselība sasniedz nulli, cīņa tiek apturēta un tiek parādīts uzvaras paziņojums.

## G. Minimālā spēlējamā versija un darba plāns

### MVP funkcijas

Pirmajā spēlējamajā versijā būs:

- Spēlētāja tēla pārvietošanās.
- Divi uzbrukumu veidi.
- Vienkāršs datora pretinieks.
- Veselības joslas un cīņas taimeris.
- Uzvaras un zaudējuma nosacījumi.
- Spēles sākšana un atkārtošana.

### Izstrādes posmi

1. **1. posms — spēles laukums un vadība.** Izveidot arēnu, spēlētāja tēlu un pārvietošanos.
2. **2. posms — cīņas mehānikas.** Pievienot pretinieku, uzbrukumus, sadursmju pārbaudi un veselības punktus.
3. **3. posms — spēles beigas.** Pievienot taimeri, uzvaras/zaudējuma paziņojumus un atkārtotas spēles iespēju.
4. **4. posms — pārbaude un uzlabojumi.** Pārbaudīt vadību, sadursmes un spēles beigu nosacījumus; pielāgot ātrumus un vizuālos elementus.

### Papildu idejas vēlāk

- Pievienot otru spēlējamu tēlu ar citu izskatu.
- Pievienot skaņas efektus un vienkāršu fona mūziku.

## H. Pārbaudes plāns

| Situācija vai sākuma stāvoklis | Spēlētāja darbība | Sagaidāmais rezultāts |
|---|---|---|
| Spēle ir sākusies, spēlētājs atrodas arēnas vidū | Nospiež `A` | Spēlētājs pārvietojas pa kreisi, bet paliek arēnas robežās |
| Pretinieks atrodas spēlētāja uzbrukuma attālumā | Nospiež `J` | Pretinieka veselība samazinās par `10` punktiem |
| Pretinieka veselība ir `10` | Nospiež `J`, kad pretinieks ir sasniedzams | Pretinieka veselība sasniedz `0`, cīņa beidzas un parādās uzvaras paziņojums |
| Spēlētāja veselība ir `0` | Turpina cīņu | Cīņa beidzas un parādās zaudējuma paziņojums |
| Cīņa ir beigusies | Nospiež `ENTER` | Sākas jauna cīņa, veselība atjaunojas līdz `100` un taimeris līdz `60` |

## I. Avoti

### Iedvesmas materiāli

- [Ultimate Mortal Kombat 3](https://www.retrogames.cz/play_604-Genesis.php) — spēles žanrs, pamatinformācija, spēles perspektīva, 2D stils un cīņas žanrs.
