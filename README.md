# Growatt — deux onduleurs SPF 6000 ES Plus

Configuration ESPHome instrumentant deux onduleurs **Growatt SPF 6000 ES Plus**
en Modbus RTU sur une paire RS485 partagée.

**La référence est le serveur Home Assistant**, dans `/config/esphome/`.
Ce dépôt est une copie versionnée. Les modifications partent du serveur.

---

## Matériel

| | |
|---|---|
| Carte | Waveshare ESP32-S3-ETH |
| Adresse IP | 192.168.0.70 |
| Onduleur 1 | adresse Modbus 1, série `KHM8F3X0XD`, firmware 100.08 / DSP 101.07 depuis le 29/09/2026 (100.06 / 101.05 avant) |
| Onduleur 2 | adresse Modbus 2, série `UYN8G3V04A`, firmware 100.08 / DSP 101.07 |
| Liaison | RS485 9600 8N1, TX GPIO17 / RX GPIO16 |
| Firmware ESP | ESPHome **2026.12.1** (build du 17/12/2026, ESP-IDF 6.1.1), migration `modbus_client` flashée le 09/11/2026 |

Jusqu'au 29/09/2026, les deux firmwares **différaient** — deux unités achetées
ensemble, fabriquées à des dates différentes. Ils sont alignés depuis, sans
effet sur la circulation à vide (section du 29/09). Cette différence a
longtemps été la piste retenue pour l'écart de régulation de 2,1 V mesuré
sorties découplées : **réfutée le 29/09**, et les essais sous charge du 03/10
ont montré un simple écart de calibration entre les deux machines (section du
03/10).

## Organisation

Seize paquets dans `packages/`, dont quatorze inclus par `growatt.yaml` ; les
deux outils de balayage restent hors compilation. Le découpage date du
23/08/2026 : le fichier monolithique avait atteint 86 000 caractères et
n'était plus réécrivable d'un bloc par l'outillage.

```
gw-ond1-mesures    capteurs Ond1
gw-ond1-libelles   libellés texte et alarmes Ond1
gw-ond1-reglages   switch / select / number, synchro AC1, fenêtres horaires
gw-ond1-divers     relevés de config en lecture seule
gw-seuils-soc      Prog 12, 13 et 21 — le cycle batterie
gw-ond2            tout l'onduleur 2
gw-horloges        les deux RTC et leur écart
gw-horloge-set     mise à l'heure depuis l'ESP
gw-pv-off          PV et générateur, commentés en attente de raccordement
gw-firmware        versions firmware des deux onduleurs
gw-comparaison     réglages comparés Ond1 / Ond2
gw-comparaison-b   complément : H39, H8, H94, H20, H3-H6, H22
gw-scan-diff       balayage H0-H98 et diff des deux
gw-bms-can         données BMS par CAN : compte rendu, aucune entité
gw-scan-ond2       test de lecture par blocs (NON inclus)
gw-scan-input      balayage input 90-3299 (NON inclus)
```

## Deux pièges, à lire avant toute modification

> **Le premier piège est caduc depuis ESPHome 2026.9.0 (26/09/2026).**
> `skip_updates` n'a plus aucun effet, `force_new_range` est déprécié, et
> les deux ont été retirés de toute la configuration — voir la section du
> 26/09 en fin de fichier. Le texte est conservé parce qu'il explique trois
> incidents datés et parce que le **second** piège, lui, reste vrai.

**`skip_updates` appartient à la PLAGE Modbus, pas à l'entité.** ESPHome
regroupe les registres voisins en une seule commande ; un item porteur de
`skip_updates` affame tous ses voisins de plage. `force_new_range: true`
protège l'item qui le porte — **mais pas les voisins de la plage qu'il vient
d'ouvrir**. Vécu deux fois : le 22/08 sur les selects, le 28/08 sur les quatre
fenêtres horaires d'Ond1.

Précision du 13/09 : `force_new_range` sur *tout* item à `skip_updates`
produisait dix-neuf trames d'un registre côté Ond2, tirées ensemble toutes
les 10 min 30. Il n'est nécessaire que face à un voisin contigu *sans*
`skip_updates` ; des voisins au même `skip` se regroupent en une trame.
Les capteurs de comparaison d'Ond2 sont passés de 19 à 8 trames, et c'est
H38 (AC1 Ond2, sans skip) qui porte désormais le `force_new_range`.

Corollaire : ne jamais dupliquer un registre déjà lu par une autre entité.
Vécu une troisième fois, et découvert le 12/09 seulement : sept registres
Ond1 étaient lus à la fois par un select ou un number et par un capteur de
comparaison en `force_new_range`. Sur le firmware d'alors, la réponse au poll
des selects était livrée à la plage du doublon — **quatre selects n'ont
jamais reçu de valeur pendant quinze jours**, sans que rien ne le signale
(ils sont `disabled_by_default`). Le mécanisme exact est décrit en tête de
`gw-comparaison.yaml`, incident n° 2.

**`Duplicate modbus command found` ne signale pas un doublon d'entité.** Le
critère est *quand* le message apparaît. En continu pendant la scrutation,
c'est une saturation — allonger l'intervalle. Une ligne isolée après une
écriture, c'est la relecture de contrôle normale.

## Ce qui n'est pas ici

`secrets.yaml` — WiFi et clé d'API, qui chiffre aussi l'OTA depuis le
26/09/2026 (il n'y a plus de mot de passe OTA). Il vit uniquement sur le
serveur, et `.gitignore` en interdit l'ajout. Sans lui, cette configuration ne
compile pas telle quelle.

## Rafraîchir depuis le serveur

Par le serveur MCP ESPHome, chemins relatifs à `/config/esphome/` :

```
esphome_pull_files(filenames=["growatt.yaml", "packages/gw-ond2.yaml", ...])
```

Le paramètre s'appelle `filenames`. Omis, l'outil ne rend que la racine.

Puis `git diff` : vide, la sauvegarde est à jour ; sinon il montre exactement
ce qui a changé.

## Flash du 12/09/2026 — passage en ESPHome 2026.8.2

Quatre changements, un seul flash :

- **Sept capteurs de comparaison Ond1 retirés** (H8, H18, H19, H20, H35, H36,
  H39) : ils doublonnaient les selects et numbers de `gw-ond1-reglages.yaml`
  et privaient quatre selects de toute valeur. Vérifié après flash sur le
  flux `/events` de l'ESP : les quatre ont désormais leur état.
- **Fenêtres horaires Ond2 (H3-H6)** : les adresses étaient croisées par
  rapport au document Growatt et aux numbers d'Ond1. Adresses échangées,
  noms conservés — aucune entité renommée.
- **`command_throttle` → `turnaround_time: 100ms`** dans le bloc `modbus:`.
  L'ancienne clé n'a plus d'effet en 2026.8.2 ; sans valeur explicite le
  défaut de 600 ms aurait triplé la durée du cycle de scrutation.
- **`gw-scan-diff.yaml` porté sur la nouvelle API** du composant
  (`std::span`, `modbus::EntityType`) : la compilation échouait sans cela.

Même soir, second flash : recherche des données BMS reçues par le CAN. Le
bloc input 90-117 du document Growatt de 2017 est **vide sur l'ES Plus**, et
un balayage de input 90-999 et 3000-3299 n'a trouvé ni SOC, ni tension, ni
cellules — seulement un **miroir des holding registers en input 108-210**.
L'onduleur ne laisse voir du CAN que le SOC (input 18), la limite de courant
(H34) et la tension de charge (H35/H36 = 57,0 V). Compte rendu dans
`gw-bms-can.yaml`, outil de balayage conservé dans `gw-scan-input.yaml`.

13/09, point 7 : le scan comparatif lisait 0/100 côté Ond2 depuis le 28/08.
Un test de neuf lectures une par une (`gw-scan-ond2.yaml`) a montré qu'Ond2
accepte tous les blocs, y compris ceux que le document interdit ; la cause
était l'empilement de dix blocs dans la file, vidée à la première
non-réponse. `gw-scan-diff.yaml` lit désormais trois blocs alignés sur 45
par onduleur, un à la fois, et compare les deux machines en entier.

**Premier balayage complet, 00:47 : 99/99 et 99/99, huit écarts, tous
attendus** — firmware (H11, H14), série (H23-H27), code usine (H80).
**Aucun réglage ne diffère entre les deux onduleurs.** L'écart de 2,1 V entre
les sorties découplées n'a donc aucun réglage pour cause ; il ne reste que le
DSP (101.05 contre 101.07). Au passage, le miroir input/holding d'Ond2 est
décalé de 113 et non de 108 : un firmware, un décalage.

Même nuit : les huit codes énumérés d'Ond2 (H1, H2, H8, H18, H19, H20, H22,
H39) sont devenus des libellés, copiés des `optionsmap` des selects Ond1 —
les deux colonnes du tableau de bord *Synchronisation* se lisent pareil. Le
capteur numérique brut reste en `internal`, le `text_sensor` a repris son nom
et donc son identifiant HA.

13/09, points 3 et 6 : les défauts et avertissements sont lus sur les quatre
registres 40-43 et les libellés tentent les deux lectures — table LCD du
manuel sur le numéro, table de bits du document Growatt sur le champ — en
affichant toujours les valeurs brutes entre crochets, parce que rien n'a
jamais été non nul et que les deux sources se contredisent ; le premier
événement réel figera le décodage. Deux entités **RTC Dérive Ond1 / Ond2**
mesurent chaque horloge contre le SNTP au moment de la lecture (positif = en
avance) ; l'ancien « Écart Ond1-Ond2 » était un artefact d'échantillonnage.
`Work Time Total` retiré (0,0 h depuis le 13/08, registre non implémenté).

## 16/09/2026 — les fenêtres horaires suivent Ond1

Les quatre fenêtres H3-H6 **ne se propagent pas** d'un onduleur à l'autre.
Vérifié le matin même : Ond1 passé à 22 h - 6 h depuis Home Assistant, Ond2
resté à 0 h - 23 h pendant des heures. Elles sont désormais **recopiées par
l'ESP**, Ond1 maître, sur le modèle d'AC1 — un `on_value` sur chaque `number`
d'Ond1, une garde qui compare au capteur Ond2 (`cmp2_h3` à `cmp2_h6` dans
`gw-comparaison-b.yaml`, qui portent un `id` depuis ce jour) et une commande
Modbus directe vers `growatt2`.

La garde met à jour le cache du capteur Ond2 juste après l'écriture. Sans
cela elle resterait vraie jusqu'à la relecture suivante — `skip_updates: 20`,
soit dix minutes — et la recopie repartirait toutes les 30 s. Si l'écriture
a échoué, cette relecture remet la vraie valeur et la recopie recommence.

Rappel utile du même jour : la fenêtre **autorise**, le SOC **déclenche**. La
charge réseau de la nuit a démarré à 02:31, quand le SOC est passé sous le
seuil *Utility Back to Battery* de 95 %, et non à l'ouverture de la fenêtre.

Au passage, les titres H3 à H6 de la vue *Synchronisation* du tableau de bord
ont été corrigés : ils portaient l'ancienne numérotation, H3 pour la charge et
H5 pour la sortie. Les entités sous ces titres, elles, étaient les bonnes.

## 16/09/2026 — gardes NaN sur les libellés d'alarme

Au démarrage de l'ESP, avant la première lecture Modbus, les capteurs de
code valent NaN et `(int) NaN` vaut INT32_MAX. *Fault Text* et *Warning
Text* affichaient donc une **fausse liste d'alarmes** — tous les bits à un,
`[40=2147483647 42=2147483647]` — pendant une trentaine de secondes après
chaque redémarrage, des deux côtés. Vu et daté : 07:45:26 le 16/09.

Les quatre lambdas de libellé rendent maintenant `{}` tant qu'un des deux
registres est NaN : l'entité reste *inconnue* jusqu'à la première vraie
lecture. Les cinq binaires `[BMS]` d'Ond1, qui testent des masques de bits,
ont reçu la même garde : sur INT32_MAX, **tous** les masques ressortaient
vrais, et ce sont des `device_class: problem`. Les capteurs *Active*, eux,
comparent des flottants — `NaN > 0` est faux — et n'ont jamais eu le défaut.

Vérifié au flash suivant, `config_hash=0x8ee5002f` à 09:11:48 : au
redémarrage de 09:12:26, plus aucune fausse liste dans l'historique, les
libellés passent de *inconnu* à *OK*, et les cinq binaires restent à *off*.

## 26/09/2026 — ESPHome 2026.9.0 : fin de `skip_updates`, OTA chiffré

L'add-on est passé en 2026.9.0. À la compilation, `modbus_controller`
avertit que **`skip_updates` n'a plus aucun effet** (retiré en 2027.3.0),
que `force_new_range` est déprécié au profit de `reuse_previous_range`, et
que `register_count` est ignoré sur les text sensors. Le remède proposé par
ESPHome pour garder des registres lents est un second `modbus_controller` à
la même adresse avec un `update_interval` plus long.

**Mesure avant de décider.** Growatt a d'abord été flashé tel quel, à 22:36,
puis le cycle a été mesuré dans l'historique Home Assistant sur des capteurs
Modbus qui changent à chaque lecture : bloc Ond2 terminé à :10 dans le cycle,
bloc Ond1 à :13, premier marqueur à :08 — soit **6 à 7 s sur 30**, contre
5 s en 2026.8.2, et pas un seul « Duplicate modbus command found » en 95 s
de flux `/events` au niveau WARN. Les 27 entités anciennement lentes (20
comparaisons Ond2, H94 Ond1, quatre firmwares, deux numéros de série) sont
relues à chaque cycle avec des valeurs justes.

**Décision : tout retirer, pas de second contrôleur.** Sans cadence par
plage il n'y a plus d'affamement, donc plus de piège n° 1 ; et sans
`skip_updates`, `force_new_range` n'avait plus rien à isoler. Trente-deux
lignes de code sont parties de six fichiers : les `skip_updates`, les
`force_new_range` (H94 Ond1, H38 Ond2, firmwares, séries), les
`register_count`. Aucune entité renommée. Les plages se forment par simple
contiguïté, H38 avec H34-H39, les firmwares H9-H14 avec H1-H8. Flash à
23:02, `config_hash=0xa6757276` : plus aucun avertissement Modbus, toutes
les valeurs revenues en six secondes, cycle terminé à :23.

**OTA chiffré.** Le mot de passe OTA coûtait 3,5 Ko de flash et ne servait
qu'aux flasheurs sans chiffrement ; le repli en clair disparaît en 2027.3.0.
Remplacé par `encryption:` avec la clé API, sur les huit appareils du
serveur. Le premier téléversement passe encore en clair, les suivants
annoncent « Encrypted connection established ». Reste un avertissement : le
point `/update` du `web_server` accepte toujours une image en clair.
**Décidé le 30/09/2026, on le laisse** : c'est `captive_portal` qui ajoute ce
point, pas le `web_server` (`ota: false` y est sans effet, testé le 27/09).
Le portail captif est gardé pour la page de secours WiFi, l'avertissement de
compilation est accepté.

**Deux pièges de mesure, appris ce soir.** Le flux `/events` du `web_server`
est cadencé à environ 8 événements par seconde : ses horodatages mesurent sa
propre file, pas le bus — il faisait croire à un cycle de 14 s. Et les
capteurs texte *RTC Ond1* / *RTC Ond2* sont des templates à 30 s, pas des
lectures Modbus : leur horodatage n'indique pas l'instant de lecture, et
leur gigue de ±3 s est le battement entre les deux minuteries.

## 29/09/2026 — Ond1 en 100.08 / 101.07 : réglages d'usine, liaison BMS, essai SBU

Ond1 a été mis à jour en **100.08 / 101.07**, comme Ond2. Le scan
comparatif ne montre plus que six écarts, les numéros de série et le code
usine H80.

**La mise à jour a remis les réglages d'usine, et Ond2 a suivi** dans les
deux minutes, par la propagation du parallèle et par les recopies AC1 et
fenêtres de l'ESP : batterie AGM, sortie SOL, charge CSO, AC1 à 30 A,
fenêtre de charge 22 h → 0 h, seuils 12 / 13 / 21 en volts (46 / 54 / 42).
Le scan, lui, ne voyait rien : les deux machines étaient identiquement mal
réglées. D'où la règle : après une mise à jour, contrôler les **valeurs**,
pas l'égalité entre les deux onduleurs.

Restauré depuis Home Assistant dans cet ordre : type de batterie LI d'abord
(les seuils changent d'unité et sont revenus seuls à 50 / 95 / 20 %), puis
UTI, SNU, AC1 10 A, fin de fenêtre 6 h. **La liaison CAN avec le BMS restait
coupée** — courant autorisé 0 A, SOC reçu 0 %, absorption 54,0 V — parce que
le protocole BMS n'est plus au Prog 36 en 100.08 : c'est l'écran **« PrCl »**
qui suit « bAtt LI » au Prog 05. Remis à L52 au clavier, tout est revenu :
110 / 55 A, 57,0 V, SOC 98 %. Prog 23 contrôlé en PAL.

Pendant la coupure, les deux onduleurs ont affiché **input 41 = 16384**
(bit 0x4000), premier avertissement réel depuis la mise en service. Il est
tombé avec le retour de la liaison : **0x4000 de 41 = perte de communication
BMS**. Ajouté au libellé *Warning Text* des deux onduleurs et au binaire
*[BMS] Communication Error*, resté à *off* pendant toute la coupure car il ne
testait que les numéros 20 et 33. Même flash : garde NaN sur *Grid
Available*, qui annonçait une coupure réseau de quelques secondes à chaque
démarrage de l'ESP.

**Essai SBU à vide, firmwares identiques, sorties couplées en PAL** (19:06 à
19:11) : Ond1 fournit 113 à 127 W et tire 160 à 171 W de la batterie, Ond2
absorbe 55 à 86 W et en renvoie 32 à 42 W, en chauffant deux fois plus vite.
C'est la boucle du 13/09. **Le firmware n'en était pas la cause.** Restent
une tolérance de partage à très faible charge ou un écart propre à Ond2 ;
l'essai sous 1 à 2 kW tranchera.

## 03/10/2026 — essais sous charge : le parallèle fonctionne, à 55 / 45

L'essai qui manquait depuis le 13/09. Charges branchées derrière les
disjoncteurs de sortie, batteries à 83 %, tout relevé dans l'historique HA
(`AC Discharge Power`, signé, là où `Output Power` reste bloqué à 0 quand un
onduleur absorbe).

**Sorties couplées, sur batterie, paliers stables :**

| Charge | Ond1 | Ond2 | Écart | Part d'Ond1 |
|---|---|---|---|---|
| à vide | +90 W | −85 W | 175 W | — |
| 860 W | 488 W | 370 W | 118 W | 57 % |
| 1 025 W | 585 W | 440 W | 145 W | 57 % |
| 1 410 W | 770 W | 640 W | 130 W | 55 % |
| 2 225 W | 1 215 W | 1 010 W | 205 W | 54,6 % |
| 2 680 W | 1 450 W | 1 215 W | 235 W | 54,5 % |

Vérifié à la pince sur le palier de 2 225 W : 10,4 A sur le disjoncteur de
sortie commun, 5,7 A sur la sortie d'Ond1, 4,7 A sur celle d'Ond2
(54,8 / 45,2 %), quand les onduleurs lisaient 5,5 et 4,5 A. Les capteurs de
courant sont justes à 4 % près, par défaut.

**Conclusion : le partage fonctionne.** Ond1 fournit en permanence 150 à
200 W de plus qu'Ond2, avec une petite part proportionnelle. À charge nulle,
ce même décalage donne +90 / −85 W : c'est toute la « boucle à vide » des
essais du 13/09, du 29/09 et du 30/09. Ni le câble parallèle ni le firmware
ne sont en cause ; c'est un écart de calibration entre les deux machines
(Ond2 régule aussi ~1 V plus bas et annonce 11 W de décharge batterie quand
les BMS lisent 0,0 A). Coût : une cinquantaine de watts à vide sur batterie.
Diagnostic clos, à ne pas rouvrir.

**Sorties découplées en PAL, un seul onduleur chargé — à ne pas refaire.**
Ond1 tient 230 V dans tous les cas, c'est la référence. Ond2 s'ajuste, et
sans liaison entre les sorties il corrige dans le vide :

| Situation | Tension Ond1 | Tension Ond2 |
|---|---|---|
| tout à vide | 230 V | 228 V |
| 0,9 à 2,1 kW sur Ond1 seul | 230 V | 239 à 247 V |
| 1,76 kW sur Ond2 seul | 230 V | 211 V |

C'est la preuve que la consigne de partage passe par le câble, et la raison
de ne jamais charger un seul onduleur dans cette configuration : la sortie
d'Ond2 sort de la plage normale.

**Le retour sur batterie a un seuil.** Repassés en UTI pour refermer le
couplage (les deux sorties sont alors le réseau, même tension, même phase),
les onduleurs ne sont pas revenus sur batterie en SBU : à 83 %, on est sous
le seuil 13 (95 %). Il a fallu couper l'arrivée EDF. À retenir pour tout
essai SBU en dessous de 95 %.

Le synoptique de Home Assistant (`custom:ems-synoptique-card`, vue
*Synoptique*) a suivi tous ces états ; il ne dessine pas encore le flux
inversé d'un onduleur qui absorbe.

## 07/10 au 28/10/2026 — trois recompilations, échéance 2027.3.0

Trois recompilations sans modification de configuration, serveur et dépôt
identiques :

- **07/10/2026**, ESPHome 2026.9.1 : aucun avertissement nouveau, coupure de
  37 s.
- **23/10/2026**, ESPHome 2026.10.0 (ESP-IDF 5.5.6) : un seul avertissement
  nouveau, `ModbusCommandItem` et `queue_command` sont dépréciés dans les
  lambdas et **retirés en 2027.3.0**.
- **28/10/2026**, ESPHome 2026.10.1 : rien de nouveau, coupure de 5 s.

Lambdas concernées : la recopie des fenêtres H3-H6 et d'AC1 vers Ond2
(`gw-ond1-reglages`), la mise à l'heure (`gw-horloge-set`) et le scan
comparatif (`gw-scan-diff`), plus les deux outils non inclus. Migrées le
09/11/2026, voir la section suivante. Le piège à éviter : côté Ond2, H3-H6 et
H38 sont déjà lus par des
capteurs (`cmp2_h3` à `cmp2_h6`, `ac1_reglage_ond2`) ; y poser un `number`
pour écrire ferait lire deux fois le même registre — le piège n° 2.

## 09/11/2026 — sortie de `ModbusCommandItem` : actions `modbus_client`

Les neuf appels dépréciés des trois paquets inclus passent désormais par les
actions `modbus_client.*` du hub `modbus`. Elles lisent ou écrivent à l'adresse
d'un esclave **sans aucune entité** sur le registre.

Les « helpers d'écriture d'entité » proposés par les notes de version 2026.9.0
n'existent que dans le `write_lambda` d'une entité. Côté Ond2, les utiliser
reviendrait à poser une entité sur H3-H6 ou H38, donc à rejouer le piège n° 2.

Dates : ces appels sont dépréciés depuis **2026.9.0**, et non 2026.10.0 ; c'est
la compilation du 23/10 qui l'a fait remarquer. Ils sont retirés en 2027.3.0.

Ce qui change, par fichier :

- **`gw-ond1-reglages`** : `write_single_register` vers `growatt2` pour H3-H6
  et H38. La garde, la mise à jour du cache et le log INFO ne changent pas.
  Nouveau : un WARN `recopie` sur refus ou non-réponse, sans relance.
- **`gw-horloge-set`** : `write_multiple_registers` sur H45-H50, avec la garde
  SNTP passée en condition. Nouveau : un WARN `rtc` sur acquittement, refus ou
  non-réponse.
- **`gw-scan-diff`** : six `read_holding_registers` explicites. L'adresse de
  début est écrite en dur dans chaque `on_response`, qui ne reçoit que
  `values`. Ond2 est rangé dans `scan_ond2` et comparé à la fin. Une
  non-réponse ne met plus le contrôleur hors ligne et ne vide plus sa file,
  comme le 28/08.
- **Partout** : l'adresse de l'esclave vient de `id(growattX)->device_address()`.
  Chaque action déclare un `on_no_response` qui rend `false`, car le
  comportement par défaut n'est pas documenté.
- **Outils non inclus**, portés le même jour (voir plus bas) :
  `gw-scan-ond2` et `gw-scan-input`.

Vérifications :

- **Entités** : `esphome config` lancé en local sur la copie d'origine et sur la
  copie patchée, avec des secrets factices. Les deux listes ont 161 entités, de
  mêmes noms et mêmes domaines, donc aucun entity_id ne change. Côté Ond2, une
  seule entité par registre sur H3-H6 et H38.
- **Flash** : compilé sur le serveur en 2026.10.2, OTA en 6,5 s. Le premier
  `esphome_install`, donné comme « expiré », avait quand même flashé : deux
  coupures de 6 s, à 09:42 et à 09:43.
- **Scan comparatif** : avant le flash (09:37) et après (09:44), 99 / 99 et
  les mêmes 7 écarts. Ce sont H23-H27 (numéros de série), H34 (valeur
  dynamique) et H80 (code usine). H9-H14 ne sortent plus depuis l'alignement
  des firmwares du 29/09. L'en-tête de `gw-scan-diff` est corrigé : les
  témoins de bon fonctionnement sont désormais H23-H27 et H80.
- **Mise à l'heure** :

  | | Dérive avant | Dérive après |
  |---|---|---|
  | Ond2 | 39 s | −5 s |
  | Ond1 | 34 s | −2 s |

  L'écart entre les deux horloges passe de 36 s à 0 s.
- **AC1** : Ond1 passé de 15 à 16 A puis remis à 15 A. Ond2 suit en 5 s à
  l'aller et en 19 s au retour. Ond1 a relu une fois l'ancienne valeur, 2 s
  après l'écriture (lecture déjà en file), sans écriture parasite vers Ond2.

Les deux outils non inclus sont portés le même jour, sur le même modèle :

- **`gw-scan-ond2`** : les neuf tests T1-T9 deviennent neuf
  `read_holding_registers` ou `read_input_registers`, chacun avec son adresse
  écrite en dur et 6 s d'écart. Chaque test trace maintenant lui-même sa
  réponse (en mots, et non plus en octets), son exception ou sa non-réponse.
- **`gw-scan-input`** : l'ancien code empilait 20 lectures par lambda, le
  schéma qui avait vidé la file le 28/08. Une boucle `repeat` de 136 tours
  envoie désormais un bloc, attend son issue (le hub en garantit une par
  requête), puis passe au suivant. Sans issue au bout de 15 s, le balayage
  s'arrête, plutôt que d'attribuer une réponse tardive au mauvais bloc.

Vérification : `esphome config` passe avec les deux outils inclus dans une
copie locale. La configuration entière, avec ces deux outils, compile aussi
en local (ESP-IDF 5.5.6), sans aucun avertissement de dépréciation. Ils
restent hors de `growatt.yaml` et n'ont pas été exécutés.

## 21/11/2026 — neutre coupé en marche sur batterie

> **Complété le 29/11/2026** : le PE des onduleurs n'était pas raccordé à la
> terre ce jour-là. Les 110 V relevés viennent probablement de là : sortie
> flottante faute de terre. Voir la section du 29/11/2026.

Essai fait au bornier d'Ond1, branchement provisoire, **sans liaison N-PE en
aval**, réseau présent, SOC 96 %. Multimètre FNIRSI 2C53T, entre N entrée et
N sortie :

| Priorité | État des deux onduleurs | Relevé |
|---|---|---|
| UTI | AC Charge & Bypass | 0 Ω (l'appareil, en automatique, est passé seul en ohms) |
| SBU | Discharge, 0 W en entrée AC | **110 V AC** |

**L'onduleur sépare donc le neutre de sortie de celui du réseau quand il est
sur batterie.** Sans liaison N-PE, la sortie est alors en neutre flottant et
un différentiel 30 mA ne déclenche pas au premier défaut. Cela vaut pour une
coupure EDF comme pour un passage en SBU, manuel ou piloté.

Ce qui n'a pas été mesuré : L-PE et N-PE, donc le potentiel de la sortie par
rapport à la terre, et le bornier d'Ond2.

À retenir :

- **Une liaison N-PE commandée par la présence du réseau ne convient pas** :
  elle reste ouverte en SBU réseau présent.
- **Elle ne doit pas non plus être fermée tant qu'un des deux onduleurs est en
  bypass** : elle relierait le neutre du réseau à la terre.
- **Ne pas la commander par cet ESP** : chaque onduleur n'est lu que toutes
  les 30 s et la liaison API tombe parfois.
- Le contact sec du Growatt est décrit par la notice (v1.0, p. 13) comme un
  signal de seuil batterie, pas de marche sur batterie.
- Pour contrôler un neutre flottant, mesurer en V alternatif haute impédance :
  le LoZ peut le ramener près de 0 V. Pas de mesure en ohms sous tension.

Chronologie dans l'historique HA : SBU écrit à 18:02:29, *Discharge* lu à
18:03:05 (Ond1) et 18:03:32 (Ond2) ; UTI écrit à 18:06:59, bypass lu à
18:07:05 et 18:07:32. Ond2 étant lu environ 3 s avant Ond1 sur un cycle de
30 s, **ces écarts ne mesurent pas un retard entre les deux onduleurs**.

Aucun changement de configuration ESP.

## 29/11/2026 — sur batterie, le neutre de sortie est à la terre

Mesures de l'utilisateur, **PE des onduleurs raccordé à la terre de la
maison** (il ne l'était pas le 21/11) :

| Mode | L-N | L-PE | N-PE | N entrée – N sortie |
|---|---|---|---|---|
| UTI (bypass) | — | 230 V | 3 V | — |
| SBU, réseau présent, sur batterie | 228 V | 228 V | 0 V (prise et sortie onduleur) | 3 V |

Lecture :

- **Le neutre de sortie reste séparé de celui du réseau** : les 3 V entre le
  neutre du réseau et la terre, lus en UTI, se retrouvent en SBU entre les
  deux neutres, et le neutre de sortie est à 0 V de la terre.
- **Il est relié à la terre par un vrai lien, pas par des capacités** : une
  sortie flottante donnerait environ 115 V / 115 V en haute impédance, ce
  qui explique probablement les 110 V du 21/11.
- **Origine probable : une liaison N-PE interne à l'onduleur**, fermée sur
  batterie. La notice v1.0 n'en parle pas (elle demande seulement un
  raccordement à la terre permanent) ; non confirmé par Growatt.
- **En bypass, pas de liaison** (3 V) : le neutre du réseau n'est pas mis à
  la terre en aval du compteur.

Pas encore vérifié :

- le déclenchement d'un 30 mA sur un défaut L-PE à une prise, sur batterie,
  avec un testeur de différentiel (le bouton test ne passe pas par la
  terre) ;
- une vraie coupure EDF, entrée AC des onduleurs ouverte ;
- Ond2 : deux liaisons en parallèle font deux points, la norme en demande un ;
- les transitions : la liaison ne doit pas se fermer avant l'ouverture du
  neutre.

Conséquence : si la liaison interne se confirme, le conjoncteur externe
prévu (iCT A9C20736) la doublerait, et le schéma de commande est à revoir
avec l'électricien. La règle ne change pas : **ni SBU ni Pilotage avant que
l'installation soit déclarée conforme par un électricien qualifié**.

Aucun changement de configuration ESP.

## 17/12/2026 — ESPHome 2026.12.1 (ESP-IDF 6.1.1)

Recompilé et flashé sans modification de configuration (dépôt propre),
build de 08:07. La 2026.12 passe à l'ESP-IDF 6.1.1 et change les clés
d'entité (Home Assistant 2026.9.0 minimum, sinon entités recréées) : relu à
08:13, 131 entités, aucune indisponible ni recréée, batterie 53,43 V lue.
Seuls les quatre capteurs du scan restent `unknown` jusqu'au prochain *Scan
comparatif*, comme après tout redémarrage.

- Aucun avertissement de configuration nouveau (relu par `esphome_compile`,
  seul reste celui du `/update`). Les deux premiers `esphome_install` ont
  expiré, ceux du compilateur C++ n'ont donc pas été lus.
- Rien dans ce dépôt ne touche les changements cassants de la 2026.12
  (`set_use_write_mutiple`, `client_info`, `set_uart_selection`, etc.).
- **Retour arrière moins anodin** : redescendre en 2026.11.x remet à zéro
  les préférences ESP32 de 8 octets ou moins.
- **Scan comparatif du 17/12 à 14:37** (18 s) : 99 / 99 registres, sept
  écarts, tous attendus — H23-H27 (série), H80 (code usine 13201 / 13202)
  et H34 = 400 / 100 (limite de charge dynamique du BMS, 240 / 100 le
  09/11). Aucun réglage ne diffère entre les onduleurs : même résultat
  qu'au 09/11, la 2026.12.1 n'a rien changé côté Modbus.

## 01/12 au 16/12/2026 — ESPHome 2026.11.1, 2026.11.2 puis 2026.11.3

Trois recompilations sans modification de configuration :

- **01/12/2026** vers 10:27, ESPHome 2026.11.1. Flash non consigné sur le
  moment, constaté le 06/12 par le `sw_version` de Home Assistant.
- **06/12/2026** à 09:20, ESPHome 2026.11.2 (ESP-IDF 5.5.6), dépôt propre.
  Aucun avertissement nouveau : il ne reste que celui du `/update` du
  `web_server`, accepté le 30/09. Les deux onduleurs relus dans les
  secondes qui suivent (tensions Ond1 et Ond2 mises à jour à 09:24), aucune
  entité indisponible.
- **16/12/2026** à 07:45, ESPHome 2026.11.3, dépôt propre, aucun
  avertissement nouveau. Même scénario : premier appel expiré sans flash
  (uptime toujours à 238 h), second appel = un seul flash. Ond1 et Ond2
  relus à 07:46, aucune entité indisponible.

Le 06/12, le premier `esphome_install` a expiré **après avoir compilé, sans flasher** :
l'appareil était resté en 2026.11.1. Le second appel a repris la compilation
(« Build configuration is up to date ») et flashé une seule fois. Avant de
relancer, comparer le `sw_version` dans Home Assistant : sur un autre ESP le
même jour, l'appel expiré avait bel et bien flashé.
