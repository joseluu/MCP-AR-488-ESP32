# TODO firmware — problèmes connus et protocole de test

## 1. Troncature silencieuse des commandes SCPI > 255 caractères

### Symptôme observé (2026-07-15, session de debug DMX)

Une chaîne SCPI composée (~280 caractères, configuration complète d'un
trigger largeur d'impulsion en `;:`) envoyée via l'action `write` provoque
sur le TDS784A :

    110, "Command header error; unexpected header termination - :"

alors que la même séquence envoyée commande par commande fonctionne, et que
des chaînes courtes (`ACQUIRE:STOPAFTER SEQUENCE;:ACQUIRE:STATE RUN`)
passent sans problème. Le chaînage `;`/`;:` est du IEEE-488.2 standard que
le scope accepte — le problème est dans la passerelle.

### Cause racine (localisée, non corrigée)

- `src/GpibWorker.h:24` — `GpibRequest.command[256]` (taille fixe).
- `src/WsServer.cpp:53-55` + `:111` — `copyTrimmed()` fait
  `strncpy(dst, src, cap-1)` : toute commande plus longue est **tronquée
  silencieusement** à 255 caractères, puis envoyée telle quelle au scope.
  La coupure tombe au hasard (en plein header ou juste après un `;:`),
  d'où l'erreur 110 côté instrument. Aucun signalement côté client.

### Impact

- Toute commande chaînée longue (configuration de trigger complète, etc.).
- **`set_setup_state` du serveur MCP est très probablement cassé** : il
  rejoue la chaîne `SET?` complète (plusieurs Ko) en un seul `write` →
  tronquée à 255 car. Jamais testé en réel à ce jour ; à confirmer (T3).

### Budget mémoire (contexte pour choisir le correctif)

- Queue FreeRTOS par copie : `QUEUE_DEPTH = 8` × `sizeof(GpibRequest)`
  (~1,5 Ko dont `payload[1200]`) ≈ **12 Ko statiques** actuellement.
- `command[256]` → `[1024]` : +6 Ko. → `[4096]` : +30 Ko (probablement trop
  d'un coup à côté de WiFi + AsyncTCP).
- Les lectures binaires (copies d'écran…) utilisent des chunks `malloc`
  transitoires (`GpibWorker.cpp:207,255`) : la pression mémoire observée
  lors des copies d'écran non compressées est **transitoire** — de la marge
  existe donc en dehors de ces fenêtres, mais un agrandissement statique de
  la queue coexisterait avec ce pic. À vérifier par T4.

### Correctifs proposés (par ordre de priorité)

1. **[indispensable, trivial] Rejet explicite au lieu de troncature** :
   dans `WsServer.cpp`, si `strlen(doc["command"]) >= sizeof(req.command)`,
   répondre `{"ok":false,"error":"command too long (max 255)"}` sans
   enfiler la requête. Élimine la corruption silencieuse quelle que soit
   la taille du buffer.
2. **[confort] Agrandir `command[]` à 1024** (+6 Ko) : couvre toutes les
   chaînes de configuration réalistes. Ajuster le message d'erreur du (1).
3. **[si rejeu SET? voulu] Commande sur le tas au-delà du buffer fixe** :
   champ `char* big_command` dupliqué par le parseur WS quand la commande
   dépasse le buffer, libéré par le worker après traitement (attention :
   libérer aussi quand `xQueueSend` échoue). Permet `set_setup_state`.
   Alternative sans firmware : découper côté client la chaîne `SET?` en
   segments < 255 car. — mais les segments de `SET?` sont relatifs à
   l'arborescence courante (`:ACQUIRE:STOPAFTER SEQUENCE;STATE 0;MODE …`),
   il faudrait reconstruire les chemins complets à chaque coupure. Fiddly.

### Protocole de test

- **T1 — mesurer la limite de bout en bout (avant/après correctif)** :
  test d'écho via `MESSAGE:SHOW "xxxx…"` (chaîne de longueur croissante)
  puis `MESSAGE:SHOW?` et comparaison de longueur ; recherche dichotomique
  200 → 300 car. Attendu avant correctif : coupure à ~255. Variante sans
  écho : chaîne de no-ops `HEADER ON;:HEADER ON;:…` de longueur exacte N
  puis `*ESR?`/`ALLEv?` (propre = passé, 110 = tronqué).
- **T2 — reproduction du cas réel** : la chaîne trigger complète (~280 car.)
  ci-dessous doit produire l'erreur 110 avant correctif, passer après :

      TRIGGER:MAIN:TYPE PULSE;:TRIGGER:MAIN:PULSE:CLASS WIDTH;:TRIGGER:MAIN:PULSE:SOURCE CH2;:TRIGGER:MAIN:PULSE:WIDTH:POLARITY NEGATIVE;:TRIGGER:MAIN:PULSE:WIDTH:LOWLIMIT 100E-6;:TRIGGER:MAIN:PULSE:WIDTH:HIGHLIMIT 400E-6;:TRIGGER:MAIN:PULSE:WIDTH:WHEN WITHIN;:TRIGGER:MAIN:LEVEL 0.15

- **T3 — rejeu de configuration complet** : `get_setup_state` →
  `set_setup_state(confirm=True)` (outils MCP) → `*ESR?` propre + vérifier
  que 2-3 réglages modifiés entre les deux sont bien revenus. Attendu
  avant correctif : échec/erreurs (troncature à 255) ; après (3) : succès.
- **T4 — mémoire** : tracer `esp_get_free_heap_size()` (et
  `uxTaskGetStackHighWaterMark` des tâches) au repos, pendant une copie
  d'écran non compressée, et pendant T2/T3, avec le buffer agrandi —
  confirmer la marge et l'absence de collision avec le pic hardcopy.
- **T5 — régression** : commandes courtes normales ; rafale de >8 requêtes
  (chemin queue pleine) ; actions binaires (`write_bytes`/`query_bytes`)
  inchangées.

## 2. Limitation mémoire des copies d'écran non compressées (constatée)

Constat utilisateur : la récupération de copies d'écran **non compressées**
bute sur une limite mémoire ; le buffer concerné n'est actif que pendant
cette fonction (allocation transitoire — cf. chunks `malloc` dans
`GpibWorker.cpp`). À documenter/instrumenter précisément à l'occasion :
taille de pic réelle, format en cause (BMP/TIFF vs PCX), et si un streaming
par chunks plus petits suffirait. Sert aussi d'entrée au budget mémoire du
problème 1 (T4).

## 3. Nom d'hôte DHCP explicite (fait en 0.5.4, 2026-12-24)

Corrigé : la passerelle s'annonce sous le nom `ar488-gpib` (`AR488_HOSTNAME`
dans `src/Version.h`, modifiable par `-DAR488_HOSTNAME=...`), affiché sur
l'OLED et le port série. Vérifié sur la carte : bail DHCP et DNS local, le
nouveau nom apparaissant environ une minute après le démarrage. Non faits :
suffixe MAC pour plusieurs passerelles et mDNS. Analyse d'origine ci-dessous.

### Constat (2026-12-24)

La passerelle a changé d'adresse IP et a été difficile à retrouver : elle
s'annonce au DHCP sous le nom par défaut `esp32-ab6904` (dérivé de la MAC),
indiscernable des autres ESP32 du réseau. Il a fallu relever les noms
inverses du sous-réseau puis sonder les candidats sur le port 80.

### Cause

`src/main.cpp`, `connectWiFi()` : aucun appel à `WiFi.setHostname()` avant
`WiFi.begin()`.

### Correctif proposé

- Appeler `WiFi.setHostname("ar488-gpib")` **avant** `WiFi.mode(WIFI_STA)`
  (avec le core Arduino-ESP32, un appel plus tardif peut être sans effet
  sur la requête DHCP).
- Si plusieurs passerelles doivent cohabiter : suffixer avec la fin de la
  MAC (`ar488-gpib-ab6904`) ou rendre le nom configurable.
- Afficher le nom d'hôte à côté de l'IP sur l'OLED et le port série.
- Optionnel : l'annoncer aussi en mDNS (`ar488-gpib.local`).

### Vérification et suite

- Après flashage et renouvellement du bail : `nslookup ar488-gpib` sur le
  DNS local renvoie l'IP de la passerelle. L'ancien nom peut subsister
  jusqu'à l'expiration du bail.
- Mettre à jour `AR488_HOST` dans le `.mcp.json` de ce projet et dans ceux
  des projets qui en ont une copie : l'ancien nom `esp32-ab6904` ne sera
  plus enregistré.
