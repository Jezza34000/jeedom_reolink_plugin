# Change log

25/12/2026

- Création des commandes NVR lorsque `GetAbility` renvoie `rspCode -12` (`getconfigfailed`) : nouvel essai CGI avec le canal, puis lecture des capacités via Baichuan (`cmd 199`) et, en dernier recours, sondes `Get*` déjà supportées par l'hôte. Les commandes (détection, lumière, alertes, etc.) ne restent plus bloquées en resynchronisation différée sur ce refus firmware

24/12/2026

- Fiabilité de l'indicateur **Caméras en ligne** dans **Santé** (#152674) : `CheckFirmware` n'est plus envoyé dans les lots du rafraîchissement périodique ni dans la détection des capacités. La commande part seule, une fois par jour et sur action **Vérifier firmware**, uniquement si l'hôte annonce `upgrade.ver >= 2`. Un échec ou un délai dépassé (15 s) est journalisé en debug, sans mise en pause de l'hôte ni passage de `ChannelOnline` à `0`. La vérification GitHub des firmwares est inchangée

23/12/2026

- Correction de la synchronisation des caméras NVR / Home Hub (#152626) : `syncNvrChannels()` n'appelle plus `eqLogic::byObjectIdEqLogicName()`, méthode absente du core Jeedom, qui faisait échouer la création des équipements avec `Call to undefined method eqLogic::byObjectIdEqLogicName()`. Les noms déjà utilisés dans l'objet parent (équipements désactivés inclus) sont désormais détectés via `eqLogic::byObjectId()`, avec suffixe `chN` en cas de collision

01/12/2026

- Compatibilité des dépendances Python 3.9 sous Debian 11 / Jeedom Smart (`resources/requirements.txt`, #152142, #152158) : ajout de marqueurs d'environnement PEP 508 afin d'installer `requests~=2.32.5` et `urllib3~=2.6.3` sous `Python < 3.10` tout en conservant `requests~=2.34.0` et `urllib3~=2.8.0` sous `Python >= 3.10` (Debian 12+), évitant l'échec `No matching distribution found for requests~=2.34.0` lors de l'installation ou mise à jour des dépendances sur Python 3.9
- Fiabilité de la remontée en ligne `ChannelOnline` dans **Santé** sur les caméras autonomes et équipements sans cron (#152142) : mise à jour immédiate de `ChannelOnline` lors d'un clic sur **Tester la connexion** (`reolink::TryConnect()`), lors d'un rafraîchissement sur un équipement dépourvu de commandes `info` à payload (`GetDevInfo` sur caméra autonome / `GetChannelstatus` sur canal NVR), lors de l'exécution réussie d'une commande d'action (`reolinkCmd::execute()`), sur réception d'événements temps réel ONVIF ou Baichuan ainsi que lors de la confirmation périodique de souscription (`cron10` / `jeeReolink.php`), avec synchronisation des équipements autonomes partageant la même IP et protection contre une mise à `0` parasite en cas de verrou local temporaire (`isLoginBusy`) ou d'erreur isolée sur `GetMdState`

27/11/2026

- Fiabilité des commandes d'action en scénario (`SetAutoFocus`, PTZ, rondes, sirène…) & resynchronisation des caméras plus anciennes (#152142) : autorisation pour les commandes d'action explicites (`reolinkCmd::execute()`) de tenter la connexion malgré une mise en pause passive du disjoncteur issue d'un rafraîchissement précédent (`>= 10 s`), tout en maintenant le blocage immédiat (`< 1 ms`) en cas d'échec récent (`< 10 s`) sous verrou `flock` afin d'éviter tout engorgement Apache/PHP lors de rafales parallèles sur un équipement réellement éteint ; limitation de la taille des lots de découverte unique (`probePayloads`) à `4` commandes hors batterie, arrêt propre de la découverte en cas de coupure réseau sans déclencher la cascade d'erreurs `Envoi de la commande impossible non loggué sur la caméra` ni supprimer de commandes existantes (`Push`/`Email`/`FTP`/`Record`/`Hdr`/`BackLight`) et plafonnement à 1 relance différée automatique ; remontée du motif technique exact et anonymisé (`HTTP 0 timeout`, `HTTP 502`, `rspCode -5`, motif du disjoncteur) directement dans l'exception `Caméra injoignable ou connexion impossible (...)` pour les journaux en niveau `Defaut`, et encodage `json_encode` des identifiants `Login` supportant les caractères spéciaux dans les mots de passe

26/11/2026

- Compatibilité Apache `AllowOverride All` (`core/php/.htaccess`) & flux local **RTSP Opus** pour `JeedomConnect` : autorisation explicite des points d'entrée authentifiés `jeeReolink.php`, `snap.php`, `stream.php` et `live.php` afin d'éviter toute erreur `HTTP 403 Forbidden` sur Jeedom 4.5 / 4.6 par défaut, pré-enregistrement automatique non-éveillant des flux dans le `go2rtc` local au démarrage du démon, et exposition sur chaque fiche caméra du champ **`RTSP Flux local (Opus)`** (`rtsp://127.0.0.1:44014/reolink_<id>_sub?video=h264&audio=opus`, prêt à copier dans `URL flux` de `JeedomConnect` pour disposer du son ambiant entrant en WebRTC malgré le codec natif AAC des caméras Reolink)
- Cache de session HTTP CGI & coalescence des rafales Zoom/Focus : réutilisation inter-requêtes du token de session Reolink en RAM (`leaseTime` `3600 s`, écriture atomique `0600` dans `/tmp/jeedom/reolink/session_*.json` avec double vérification sous `flock` et fermeture préalable `cmd=Logout` de l'ancien token lors du renouvellement afin de n'occuper qu'un seul slot de session NVR sans saturation `rspCode -5`), renouvellement transparent sur `rspCode -6`/`-21` et sur capture `SendSnap`, coalescence serveur des consignes `StartZoomFocus` (`SetZoom` / `SetFocus`) supplantées avant même l'ouverture de la connexion caméra et debounce client `180 ms` sur les boutons Zoom/Focus du lecteur Live pour éliminer les erreurs `Caméra injoignable ou connexion impossible (StartZoomFocus)`, les sauts arrière d'optique et les écritures concurrentes dans le cache Jeedom lors de clics rapides
- Activation optionnelle du **Live WebRTC & Microphone** dans la configuration du plugin (`enable_webrtc`, désactivé par défaut) : le lecteur Live (modale, tuiles Dashboard/Design et WebView `live.php`) utilise par défaut uniquement le flux **fMP4** compatible sans configuration avec tous les reverse proxies HTTPS (Apache, Nginx, DNS Jeedom, Cloudflare) sans exposer ni ouvrir le port ICE `:44012` sur le réseau (`webrtc.listen: ""`) ; l'activation explicite dans la page de configuration du plugin (accompagnée d'un bouton d'aide ouvrant une modale détaillée sur fMP4 vs WebRTC, l'ouverture réseau LAN / publique NAT, la sécurité DTLS-SRTP du port ICE, d'un champ optionnel `Candidats ICE externes` et d'une relance automatique du démon à la sauvegarde) débloque les boutons **WebRTC** et **Parler** ainsi que l'écoute ICE `:44012`, tout en maintenant en permanence le pont local `127.0.0.1:44013` (*RTSP Talk local*) actif pour l'interphonie dans `JeedomConnect` et en fiabilisant le repli automatique ICE → fMP4 sans double rechargement
- Tuile vidéo Dashboard / Design 3 modes, modale Live enrichie, WebView `JeedomConnect` & commande scénario `Envoyer une capture` (#152094) : ajout sur chaque équipement caméra du sélecteur **Tuile Dashboard / Design** proposant `Commandes seules` (défaut, rétrocompatible avec le plugin `Caméra`), `Vignette périodique + Live / Interphone au clic` (rafraîchissement configurable avec `IntersectionObserver` et `no_wake` pour ne jamais réveiller les caméras sur batterie en veille) et `Live direct automatique` (démarrage/arrêt automatique selon la visibilité à l'écran et de l'onglet navigateur, replié automatiquement en vignette sur batterie) via un lecteur JS partagé `desktop/js/reolink.player.js` ; enrichissement de la modale Live (**Zoom -/+**, **Focus -/+**, **Presets PTZ** avec enregistrement direct `SetPtzPreset` CGI & Baichuan `cmd 19`, **Rondes PTZ** démarrage/arrêt, **Réponse rapide** vocale sur sonnettes, **Plein écran**) ; ajout de la page WebView autonome `core/php/live.php` authentifiée par jeton révocable par caméra (avec boutons copier/régénérer et URL RTSP Talk locale affichés dans les détails techniques de l'équipement pour l'intégration `JeedomConnect`) ; ajout de la commande action message native **`Envoyer une capture`** (`SendSnapshot`, `generic_type: CAMERA_TAKE`, `CAMERA_PRESET` sur `SetPtzByPreset`) permettant d'envoyer un cliché JPEG dans n'importe quel scénario Jeedom (Telegram, Mail, Discord, JeedomConnect…) sans dépendre du plugin `Caméra`
- Support complet des sonnettes **Reolink Video Doorbell** (PoE / WiFi / Batterie) et carillons sans fil **Reolink Chime** (`DingDong`, #152094) : ajout dans l'onglet **Éclairage & Audio** (uniquement sur les équipements disposant réellement de chaque capacité) des réponses vocales rapides (`GetQuickReplies`, `QuickReplyPlay` via `GetAudioFileList` / Baichuan `cmd 347` & `349`), de la réponse automatique (`SetAutoReplyEnable`, `SetAutoReplyFile`, `SetAutoReplyTimeout` via `GetAutoReply`/`SetAutoReply` & `cmd 427/428`), du contrôle de l'anneau LED du bouton (`SetDoorbellLed` via `eDoorbellLightState` / `cmd 208/209` avec contournement du bug `channel: 0` des NVR), des réglages audio dédiés sonnette (`SetTalkVolume`, `SetVisitorVolume`, `SetVisitorLoudspeaker` via Baichuan `cmd 264/265`), ainsi que du pilotage des carillons sans fil **Reolink Chime** appairés sur une sonnette, un canal NVR ou un **Reolink Home Hub** (`ChimeOnlineState`, `RingChime`, `SetChimeVolume`, `SetChimeLed`, `SetChimeVisitorTone`, `SetChimeSilent` via `DingDongOpt` & Baichuan `cmd 484..487` / `609..610`), dans le strict respect de la veille des sonnettes sur batterie
- Live multi-flux, coexistence `go2rtc` avec `JeedomConnect` & audio bidirectionnel universel Baichuan (#138, #152094) : déplacement de l'instance `go2rtc` interne sur les ports dédiés `127.0.0.1:44011` (API) et `:44012` (WebRTC ICE, configurables dans la page du plugin et vérifiés dans **Santé**) afin d'éliminer tout conflit de ports avec `JeedomConnect` (`:1984`/`:8555`), enregistrement multi-sources en mémoire (`-c /dev/null`, `PUT /api/streams`) avec piste `ffmpeg#audio=opus` pour le son entrant WebRTC et `#backchannel=0` sur les flux passifs, détection automatique de l'ensemble des flux supportés par chaque caméra (`Low sub`, `Fluent ext` HTTP-FLV H.264, `High main`, 2e objectif `Téléobjectif Low/High` sur les caméras double-objectif `supportAutoTrackStream` type `TrackMix` en autonome comme derrière NVR, et repli `JPEG cmd 109` en mode Baichuan seul), et ajout du pont local RTSP backchannel `resources/demond/baichuan_talk.py` (`127.0.0.1:44013` → Baichuan TCP `9000` `cmd 10/201/202/11` `16 kHz IMA-ADPCM` `01wb`) permettant l'audio bidirectionnel (**Parler**) aussi bien sur les caméras/sonnettes autonomes que derrière NVR classique ou Home Hub
- Organisation des commandes par onglets thématiques & allègement de la tuile Dashboard par défaut : remplacement de la liste unique **Commandes** par 6 onglets de premier niveau adaptés dynamiquement aux capacités de l'équipement (**Détections & IA**, **PTZ & Rondes**, **Éclairage & Audio**, **Alertes & Enreg.**, **Image & Encodage**, **Système**, avec masquage automatique des catégories vides et compteurs), ajout d'une barre de filtrage instantané par type (**Toutes** · **Infos (lecture)** · **Actions**) et par recherche texte, réduction de la sélection `isVisible` initiale à la création aux seules commandes courantes (~12–16 commandes sur une caméra PTZ + IA au lieu de plus de 70, sans écraser les choix existants lors des mises à jour ou resynchronisations), et ajout d'un bouton **Affichage par défaut** (sur confirmation) permettant d'appliquer ce profil allégé en un clic sur les équipements déjà créés
- Vérification des mises à jour firmware : exclusion complète des équipements désactivés (`isEnable != 1`) dans l'interface (fiche équipement, modale de vérification unitaire, vue liste et modale **Santé**), remise immédiate à zéro de `NewFirmwareState` à la désactivation et affichage explicite de l'état neutre `Inactif — données non actualisées` sur vérification unitaire d'une fiche désactivée afin d'éviter les faux positifs sur d'anciens équipements de test (#152056)

25/11/2026

- Correction du plantage MySQL `1054` à l'ajout / sauvegarde d'équipement (`Unknown column 'lastBaichuanSyncHash' in 'INSERT INTO'` / `UPDATE`, #152106) : préfixage de `$_lastBaichuanSyncHash` par un underscore afin que l'ORM Jeedom (`utils::o2a()` / `DB::buildField()`) ne persiste pas la propriété statique interne comme colonne SQL de `eqLogic`, et capture complète de `\Throwable` dans `reolink.ajax.php`
- Protection anti-saturation de Jeedom lorsqu'une caméra est plantée ou hors ligne (`Too many connections` SQL / blocage Apache & `plugin::cron`, #152113) : ajout d'un disjoncteur par hôte (`reolink::host_down` avec mise en pause exponentielle `30 s → 60 s → 120 s` et levée immédiate sur test/rafraîchissement manuel ou `Reboot`), remplacement du `flock(LOCK_EX)` bloquant par un verrou non bloquant borné à `2 s` avec re-vérification du disjoncteur, réduction des timeouts HTTP cURL (`3 s` connexion / `6 s` total), suppression des 3 retries aveugles sur timeout cURL (`HTTP 0`) ou erreur passerelle interne (`HTTP 502/503/504 Bad Gateway nginx`), suppression du double `login()` dans `SendSnap()`, vérification stricte de l'état actif du plugin et de l'équipement dans `reolink::getSnapshot()`, `snap.php`, `stream.php` et `jeeReolink.php`, verrou non bloquant + budget temps `45 s` dans `reolink::cron()`, et abaissement du timeout ONVIF du démon de `30 s` à `8 s`
- Stabilité des sessions push **Baichuan TCP (port 9000)** (`resources/demond/baichuan_push.py`) : abaissement de l'intervalle de keepalive applicatif de `50 s` à **`20 s`** (avec ajustement adaptatif jusqu'à `9 s` aligné sur `reolink_aio` et `SO_KEEPALIVE` TCP) afin d'envoyer le keepalive (`cmd 93` / `cmd 31`) avant l'expiration du délai d'inactivité de ~30 s des caméras autonomes Reolink ; reconnexion immédiate (`1 s` au lieu du backoff exponentiel `40–45 s`) et journalisation en `DEBUG` lors d'une fermeture propre de socket par la caméra sans perte d'événements ni bruit dans `reolinkd`

24/11/2026

- Page et modale **Santé** du plugin (`reolink::health()` & `desktop/modal/health.php`) : indicateurs synthétiques dans **Analyse → Santé** (équipements actifs, caméras en ligne, disponibilité locale `go2rtc` `127.0.0.1:1984`, mises à jour firmware) et bouton **Santé** sur la page du plugin affichant l'état consolidé de tous les NVR, Home Hub et caméras (rôle, modèle/révision, mode d'accès et d'événements, statut en ligne/veille, batterie, firmware et dernière communication) en lecture purement locale (zéro requête réseau vers les caméras, zéro réveil batterie)
- Scènes / Modes Reolink sur **Reolink Home Hub / Home Hub Pro** (`GetScenes`, `SetScene`, `SetSceneState`) : prise en charge native par le protocole Baichuan (`cmd 199` `<sceneModeCfg>`, `cmd 603` `sceneListID`, `cmd 604` `sceneCfg`, `cmd 601/602` `sceneModeCfg` — vérifié sur firmware Home Hub `v3.3.0.601`), avec détection automatique de la capacité sur l'équipement hôte (aucune commande superflue créée sur les NVR classiques), remplissage dynamique du sélecteur **Activer une scène** (`-1` = Désactiver + scènes personnalisées `Home`, `Away`, `Night`…) et synchronisation temps réel des changements de scène déclenchés depuis l'application Reolink (`cmd 601` push)
- Mode d'événements temps réel **Baichuan TCP (port 9000)** par équipement & état canal/veille `cmd 145` : nouveau sélecteur **Mode d'événements temps réel** sur les équipements HTTP/HTTPS (caméras autonomes, NVR et Home Hub, avec héritage automatique sur les canaux enfants) permettant d'opter au choix pour `ONVIF (webhook HTTP)` ou `Baichuan TCP (port 9000)` sans ouvrir de port webhook entrant vers Jeedom, et prise en charge temps réel des trames push `cmd 145` (`ChannelInfoList` : `ChannelOnline` et `BatterySleepState`, incluant les états `standby`, `pwdError`, `connectFailed` et `unsupportedFirmware` des Home Hub / NVR ainsi que les hôtes `HVR` et `DVR`)
- Découverte automatique des caméras NVR / Home Hub en un clic (**Synchroniser les caméras du NVR**) : nouveau bouton sur la fiche d'un NVR ou Reolink Home Hub parent interrogeant `GetChannelstatus` pour créer automatiquement un équipement Jeedom par canal caméra peuplé (y compris caméras sur batterie en veille, tout en ignorant les emplacements NVR vides et sans dupliquer les canaux déjà existants), avec récupération automatique des informations, création des commandes et lecture initiale des états
- Fiabilité de l'état en ligne (`ChannelOnline`), `Tester la connexion` par canal & alertes démon : passage immédiat de `ChannelOnline` à `0` lorsque l'équipement hôte (caméra autonome ou NVR) est injoignable lors du rafraîchissement et remise à `1` même lorsque `GetMdState` n'est pas actif ; vérification effective de `GetDevInfo` et de la présence/état du canal (`GetChannelstatus`) lors d'un clic sur **Tester la connexion** ; temporisation sur 2 cycles `cron10` consécutifs des alertes de souscription ONVIF afin d'absorber les redémarrages planifiés (`AutoMaint`) sans fausse alerte dans le Centre de messages ; harmonisation du format d'horodatage des journaux Uvicorn dans `reolink_daemon`
- Vérification des mises à jour firmware officielles Reolink : nouvelle option dans la configuration du plugin (`check_fw_github`, activée par défaut) s'appuyant sur l'index communautaire `AT0myks/reolink-fw-archive` tout en filtrant strictement les liens HTTPS hébergés sur les serveurs officiels Reolink (`home-cdn.reolink.us`, `*.reolink.com`, `reolink-storage.s3.amazonaws.com`) ; vérification quotidienne (`cronDaily` avec cache local 12 h), tuile **Vérifier les firmwares** sur la page d'accueil du plugin avec tableau récapitulatif et téléchargement direct (`.zip`), badge d'état + bouton de vérification sur la fiche équipement (`Version firmware`), et mise à jour des commandes `NewFirmwareState` / `LatestFirmware` / `CheckFirmware` sur tous les équipements (caméras autonomes HTTP/HTTPS, mode Baichuan port 9000, NVR et caméras rattachées y compris sur batterie sans réveil)
- Masque de confidentialité sur dômes PTZ 3D (`RLC-823S2`, #148) : conservation des coordonnées des zones de masquage existantes (`screen` + `block` lus via `GetMask`) lors de `SetMask` et préservation du champ `enableMaskTrack` sur les firmwares PTZ à masquage dynamique 3D

23/11/2026

- Événements push temps réel Baichuan, Sirène, IA & Diagonales PTZ (#130, #134, #136) : écoute persistante des notifications push Baichuan `cmd 33` (`AlarmEventList` via souscription `cmd 31`, sans dépendance Python supplémentaire grâce à OpenSSL `libcrypto`) dans le démon `reolinkd.py` pour remonter en temps réel `EvMotion`, `MdState`, `EvPeopleDetect`, `EvDogCatDetect`, `EvVehicleDetect`, `EvFaceDetect`, `EvPackageDetect`, `EvVisitor` et `SetPrivacyModeState` (`cmd 623`) sur les caméras en mode `Baichuan (port 9000 uniquement)` ; exposition de `supportAudioAlarm` (`AudioAlarmPlayTimes`, `SetSirenVolume`, `SetSirenVolumeState`) et `supportPtzCheck` dans `reolinkBaichuanAdapter` ; respect des capacités IA réelles par canal dans `GetAiState` (`aitype`/`cmd 299`) et nettoyage automatique des commandes `Ev*Detect` non supportées ainsi que `EvLastOnvif*` en mode Baichuan ; envoi des commandes `PtzControl` `cmd 18` en `lowerCamelCase` (`leftUp`/`rightUp`/`leftDown`/`rightDown`/`stop`) et maintien des 8 directions PTZ sur les caméras à vitesse variable (`supportPtzSpeed` / bit 6 de `ptzControl` : `TrackMix`, `RLC-823S2`) tout en conservant 4 directions sur les motorisations pas-à-pas mono-axe (`E1`, `E1 Pro`, `E1 Zoom`, `E1 Outdoor`, `E321`)
- Directions PTZ dynamiques (#136) : adaptation automatique de `SetPTZmoove` (`Mouvement PTZ`) et des flèches de la modale Live sur 2 (`Left`/`Right`), 4 (`Up`/`Down`/`Left`/`Right` — ex. gammes `E1`, `E1 Zoom`, `E1 Outdoor`, `E321` dont le contrôleur moteur ne gère qu'un axe à la fois) ou 8 directions avec diagonales (`LeftUp`/`RightUp`/`LeftDown`/`RightDown` — ex. `RLC-823S2`, `TrackMix`) selon `ptzDirection`, `supportPtzSpeed` et `ptzCtrl` (`GetAbility` / Baichuan `cmd 199`)
- Documentation & Compatibilité : mise à jour de `plugin_info/info.json` et `README.md` (support direct Baichuan port 9000 pour `E1`/`E1 Pro`/`E321`/`Lumus`, support `Argus`/batterie et `Bxxx`/`Dxxx` via NVR ou Home Hub, et explication technique des modèles non supportables en direct)
- Mode Baichuan E321 (#130, #134) : filtrage de `WhiteLed` selon `ledCtrl`/`lightType` (caméras sans projecteur), exclusion de `PtzPatrol` sur `<cruiseList />` vide (`ptzPatrol=0`), détection du suivi automatique `aiTrack` via `cmd 299` (`smartTrack`/`smartTrackPt`), détection `sdCard`/`recPreRecord` depuis `DeviceInfo` au login et lecture des résolutions/codecs `StreamInfoList`
- Ergonomie, Unités & Rondes PTZ (#136) : suppression de l'unité erronée sur `SetAutoReturnPtzGuardPointState`, ajout des unités `Kbps` et harmonisation `Débit Stream1/2` (avec synchronisation automatique des unités à la resynchronisation), affichage `Ronde 1` à `Ronde 6` aligné sur `Cruise 1..6` (clés `0..5` préservées pour les scénarios), ajout de l'état `SetSpeedState` lié au curseur `SetSpeed` et clarification de l'aide `SetAutoFocus`
- Commandes ISP, Encodage & ONVIF (#136) : correction des valeurs API `SetAntiFlicker` (`Other`), `SetExposure` (`Anti-Smearing`) et `SetBackLight` (`Off`/`BackLightControl`/`DynamicRangeControl` conditionné à `ispBackLight`) avec filtrage dynamique via `GetIsp` (`action=1`), remontée cron de `SetEncodingst1State`/`SetEncodingst2State` sur les flux mono-codec H.264 et retrait des sélecteurs de codec fixes/vides, suppression de la commande morte `EvMotionAlarm`, restriction de `EvVisitor` aux sonnettes (`Doorbell`) et garde sur `ptzPatrol` vide
- UID caméra autonome (#137) : correction de la requête `GetP2p` (casse officielle IPC), prise en charge des caméras autonomes avec canal `0` renseigné et fallback Baichuan `cmd 114` lorsque le compte HTTP est restreint

22/11/2026

- Actions V20 sur caméras autonomes vs NVR : envoie et lit automatiquement `enable` (`0`/`1`) sur les caméras autonomes (`SetEmailV20`, `SetFtpV20`, `SetPushV20`, `SetRecV20`, `SetBuzzerAlarmV20`) tout en conservant `scheduleEnable` par canal derrière un NVR, sans recréation de commandes requise (retours Community)
- Mode de connexion Baichuan seul (port TCP 9000 uniquement, issue #130) : nouveau type de connexion `Baichuan (port 9000 uniquement)` via `reolinkBaichuanAdapter` pour les caméras sans HTTP/HTTPS/RTSP/ONVIF (ex. `Reolink E321`), captures JPEG natives par `cmd 109` (`SendSnap` compatible widget Jeedom et plugin `camera`), pilotage complet (identité `80`/`318`, capacités `199`, PTZ/presets/garde/zoom `18`/`19`/`190`/`331`/`332`/`294`/`295`, IR/PowerLED/Floodlight `208`/`209`/`289`/`290`, image/ISP/OSD/encodage `26`/`25`/`296`/`297`/`44`/`45`/`56`/`57`, sirène/audio `263`/`264`/`265`, MD/IA/enregistrement `46`/`47`/`299`/`300`/`81`/`82`, événements `33`, confidentialité `574`/`575`), et bouton Expert **Diagnostic Baichuan (XML)** générant un export XML complet anonymisé
- Rondes PTZ, Zoom/Focus, Diagonales PTZ & IR (#119, #129) : dé-cumul automatique des étapes `GetPtzPatrol` inter-slots (`normalizePatrols`), activation de `ptzPatrol` sur `TrackMix` (`ver=0`) et vidage/désactivation de slot compatible `TrackMix`, calibrage dynamique des bornes `minValue`/`maxValue` de `SetZoom` et `SetFocus` via `GetZoomFocus` (`1000..6000` sur `TrackMix`, `0..1050` sur `RLC-823S2`), ajout des 4 diagonales PTZ (`LeftUp`, `RightUp`, `LeftDown`, `RightDown`), option `On|Activer` sur `SetIrLights` et synchronisation automatique des `listValue` statiques existantes
- Synchronisation plugin Caméra : renseigne `protocole` (`http`/`https`) et `port` web (`80`/`443` ou personnalisé) conformes au sélecteur du plugin officiel `camera`, inscrit explicitement le port RTSP (`:554`) dans `cameraStreamAccessUrl`, et resynchronise l'objet parent lorsqu'il est défini (retour #117)
- Privacy Mode : ignore le poll HTTP `GetAiState`/`GetMdState` du callback ONVIF `jeeReolink.php` pendant le Mode confidentialité ou la fenêtre de réveil HTTP `waitHttpPortReady`, évitant l'erreur transitoire « Réponse vide » lorsque ONVIF redémarre 1 s avant nginx/HTTPS (retour #122)

21/11/2026

- Caméras sur batterie via NVR / Home Hub : commandes `Batterie` (+ jauge native Jeedom), `Batterie en charge`, `État de charge`, `Température batterie` et `Mode veille (état)` (`GetBatteryInfo` / `GetChannelstatus` + fallback Baichuan `cmd 253` / `145`), support `HOMEHUB` / `WIFI_NVR`, polling économe `NONE_WAKING_COMMANDS` aligné sur Home Assistant (`reolink_aio`), cache snapshot en veille et réveil passif sur événement ONVIF
- Privacy Mode : alignement de la sortie de veille Baichuan sur `reolink_aio` (maintien session + drain push `623` sans toucher `NetPort` `cmd 37/36`), vérification CGI HTTP 200 réelle (`waitHttpPortReady`), purge du cache du plugin Caméra et `refreshNFO` post-réveil, gardes NVR/Standalone unifiés (retour #122)
- Rondes PTZ : activation automatique de l'emplacement (`enable=1`) à l'ajout d'une étape pour éviter la purge firmware (`preset: null`) et clarification de l'action `Désactiver` vs `Arrêter` (issue #119)
- Performances UI : ouverture équipement et onglet Commandes accélérés (préchauffage async `jeedom.getConfiguration`, rendu différé de `#table_cmd` en `DocumentFragment` hors-DOM, options `info` mises en cache, sauvegarde sans réécriture SQL des commandes non ouvertes, icônes lazy/async et `content-visibility`)
- UI rondes PTZ : Activer/Désactiver en vrais boutons Jeedom (vert/orange), plus le toggle radio Bootstrap illisible en Dark
- UI : assistant cron Auto-actualisation branché et pré-rempli ; rondes PTZ Activer/Désactiver lisible en Dark ; aide `?` cliquable et colorée (`--al-info-color`) sur chaque commande (description + valeurs détaillées, sans recréation requise) ; corrections orthographiques FR et i18n `en_US` / `es_ES` (issue #119)
- Privacy Mode : sortie propre sur caméra autonome (poll Baichuan 574, réouverture HTTP/HTTPS via cmd 37/36, fenêtre de réveil anti-spam Login HTTPS du widget Caméra) — retour Community / PR #92
- Live `go2rtc` : dépendances détectent le binaire manquant après MàJ ; téléchargement atomique avant fin d'install ; démon relance `go2rtc` si arrêté ; config inline (plus de `go2rtc.yaml` / RTSP `:8554`) ; erreur explicite si `127.0.0.1:1984` injoignable (issue #118)

20/11/2026

- NVR/canaux : modèle caméra via `GetChnTypeInfo` (ex. E1 Outdoor PoE) au lieu du modèle NVR ; commandes host (NTP/firmware/HDD/UPnP…) uniquement sur le parent NVR ; sync plugin Caméra avec `device` mappé
- Stabilité : validation des options `select`/`slider` (plus d'erreur « valeur à inserer »), listes `SetEnc` auto-peuplées, refus des `size` vides
- IA : filtre `supportAiFace`/`supportAiPackage` (+ `GetAiState`) ; RMW `SetBuzzerAlarmV20` / `SetAiAlarm` ; `CheckFirmware` throttlé 12 h/IP
- API : `-12`/`-17` sans retry/`ERROR` ; `deamon_start` détecte vraiment l'échec ; `sendToDaemon` avec timeout ; gardes `is_object`
- Pont plugin Caméra : `reolink::getSnapshot` (Snap CGI authentifié par token), `syncCameraPlugin`, URLs RTSP `GetRtspUrl`
- `GetHddInfo` : garde PHP 8 si pas de carte SD / `HddInfo` vide, clés partielles et `capacity <= 0` (évite DivisionByZero)
- Live : fMP4 par défaut, coupure propre à la fermeture/changement qualité (plus de workers Apache bloqués), PTZ pas/clic via `value.select`, projecteur OK
- Live vidéo : `go2rtc` (Low `sub` H.264 / High `main` H.265), proxy `stream.php`, modale Live
- Surveillance HTTP : Buzzer canal/NVR, enregistrement manuel, IA Visage/Colis, GetAlarm V1, CheckFirmware/UpgradeOnline, NTP/SyncTime
- Encodage dynamique `SetEnc` (résolution/FPS/bitrate/codec main+sub depuis `range`), ISP (HDR/Binning/seuil Jour-Nuit/Exposition/BackLight), RMW `SetWhiteLed`
- ONVIF : parse XML par `NotificationMessage` + canal `Source`, events IA sans remettre `motion` à 0
- Démon : suppression du `ping` ICMP (CAP_NET_RAW) ; health-check via socket TCP ONVIF uniquement
- Routage NVR : événement ONVIF filtré sur le canal `Source` ; lecture AI PHP 8 sûre (`alarm_state` ou entier)
- `cron10` : port `onvifPort` (fallback `port_onvif` / 8000) ; `cron` ne force plus `MdState=0` si démon down
- `refreshNFO` : V20 `scheduleEnable` (Push/Rec/Ftp/Email), FPS/`bitRate` GetEnc, HddInfo vide, `bSmartTrack`, Md/AiAlarm PHP 8
- Actions `Set*` : payloads V20/`channel` corrigés, Reboot, Read-Modify-Write (Enc/Isp/Osd/RecV20/AiCfg), `action:0` + garde PHP 8
- Privacy : `cron10` ignore ONVIF si `SetPrivacyModeState=1` (autonome) ; Baichuan `subItem` + message `sigVer=v3`
- Mode confidentialité (Privacy Mode) via Baichuan TCP 9000 : commandes `SetPrivacyMode` / `SetPrivacyModeState` (E1 Zoom…), garde anti faux-positif (remoteAbility + cmd 574), skip HTTP si privacy ON
- Fix création/sauvegarde d'équipement : `Unknown column 'cnxByIp'` (cache connexion renommé `$_cnxByIp`, convention Jeedom)
- Commandes non supportées : sondage réel des `Get*` à la création/mise à jour, choix automatique V1 vs V20, nettoyage sûr (conserve les commandes utilisées dans scénarios)
- Payloads corrigés : `GetAiCfg` / `GetPowerLed` avec canal ; Zoom/Focus via `supportZoom`/`supportFocus` ; subability AI / preRec
- Runtime : filet `unsupported_payloads` (codes francs immédiats, `-12`/`-17` après 3 échecs canal en ligne)
- Fiabilité : timeouts cURL 5/15 s ; `refreshNFO` ne fait plus `exit()` si une caméra est hors ligne ; resync différé (`needs_cmd_resync`)

19/11/2026

- Support NVR : canal équipement (`defined_channel`), souscriptions ONVIF sans doublon, lecture MD/AI par canal
- API : conservation des réponses valides d'un lot quand une commande n'est pas supportée ; auth token corrigée (PHP 8)
- Logs : appareil hors ligne (`device offline`) en warning sans retries agressifs ; équipement parent NVR ignoré par les boucles caméra
- Nouvelle commande `ChannelOnline` (canal joignable ou non)
- PTZ Patrol : commandes Start/Stop/Get, états `PtzPatrolState` / `PtzPatrolId`, modale de gestion des rondes (presets, vitesse, dwell)
- Démon : transmission des credentials Jeedom via variables d'environnement (corrige le Permission denied sur `jeedomcreds` / webhook)
- Dépendances Python : `urllib3` 2.8 et `requests` 2.34 (alertes Dependabot)
- Démon : fix fuite mémoire (Timer récursif), compatibilité Python 3.13, Session HTTP réutilisée, threads daemon
- Démon : `--socketport` honoré, cycle idle désactivé, arrêt propre du webhook, timeout ONVIF
- Webhook : état motion/AI isolé par IP caméra
- ONVIF : headers non mutés, UTC moderne, `renewtimer` corrigé
- API : session éphémère (login → commandes → logout), cache connexion par IP, verrou anti-stampede, plus de token orphelin

03/01/2025

- Fix une fuite mémoire sur le démon. Merci @Mips2648
- Plusieurs corrections de bugs mineurs

22/06/2024

- Ajout detection IA Chien/Cat Merci @jmvedrine
- Mise à jour des modèles supportés dans la description

21/06/2024

- Fix pour fonctionnement sur version inférieur à Debian 12. Merci à @Mips2648

20/06/2024

- Plusieurs corrections de bugs
- Mise à jours des dépendances et du démon pour compatibilité Debian12
- Version minimale Jeedom: 4.2
  
Merci @Mips2648
- Fix des problèmes de sécurité

10/03/2024
- Ajout de nouvelles détection depuis la souscrption ONVIF
- Amélioration communication entre daemon et plugin
Merci @t0urista 

21/12/2023
- Update vulnerable package in requirements.txt 

28/10/2022
- Bug fix RefreshInfo

18/10/2022
- Bug fix API (is_loggedin)

27/07/2022
- Bug fix for Atlas Jeedom (py wheel)

16/07/2022
- Bug fix sur le fichier reolinkapicmd.json (Merge Pull request depuis @mnpg)

15/07/2022
- Mise à jour du README.md (Merge Pull request depuis @mnpg)
- Code improvement

09/07/2022
- Ajout de la commande MD Sensibilité (Merge Pull request depuis @mnpg)

21/06/2022
- Ajout de la commande PTZGuard (Merge Pull request depuis @mnpg)

12/06/2022
- Merge Pull request depuis @Micka41 (Ajout de la commande Mode led blanche)

10/06/2022
- Sur la page équipement : ajout des informations des ports, et s'il sont activés ou pas (si la caméra remonte l'information)
- Daemon : ajout de vérification supplémentaire pour contrôler si la caméra répond au ping, et si le port ONVIF est actif.
- Divers bugs fix

01/06/2022
- Ajout des options de configuration suivantes :
    - Taille des block commandes
    - IP de callback du webhook
    - Port du webhook
- Modification/Ajout d'information dans le README
- Suppression des imports inutiles du daemon


31/05/2022
- Merge Pull request depuis @Micka41 (ajout de la commande TrackAI)
- Modification log level sur le daemon
- Correction détail dans info.json

30/05/2022
- Passage Jeedom stable

11/03/2022
- Ajout d'un daemon permettre la souscription aux évènements ONVIF (détection de mouvement en temps réel)

27/02/2022
- Merge Pull request depuis @mnpg (ajout de commandes AI)

20/02/2022
- Refonte de la gestion du refresh du plugin
- Détection ou non si la caméra est IA (adaptation des commandes en fonction)
- Bug fix

30/01/2022
- Bug fix masque vie privée état non remontée
- Bug fix Enregistrement : Pre/Post/Overwrite état non remontée
- Ajout support Led Blanche
