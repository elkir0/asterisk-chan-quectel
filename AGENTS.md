# asterisk-chan-quectel

Fork Homenichat du pilote Asterisk `chan_quectel` de RoEdAl (modems GSM Quectel EC25 et SimCOM), en C,
avec CMake. Le `README.md` est celui de l'amont ; nos correctifs audio sont expliqués dans `HOMENICHAT.md`.

## Deux branches, deux usages

| Branche | Base | Sert à |
|---|---|---|
| `main` | RoEdAl `ao2` (`625ac2b`) + correctifs UAC | box CM4 + EC25, gelées hors production |
| `homenichat-os/uac-ext` | RoEdAl `5552c365` + 4 correctifs | Homenichat OS (Yeastar P550), qui en embarque une copie |

- Ne pas fusionner l'une dans l'autre : le verrouillage des canaux diffère. Au banc (10/2026), `main`
  s'interbloquait quand le correspondant raccrochait pendant un appel ALSA.
- Les box BLIIOT en production ne compilent pas ce dépôt : leur installeur prend RoEdAl `5552c365` et y
  applique les patchs de `../homenichat-serv/scripts/bliiot/patches/`. Un correctif qui les concerne se
  porte là-bas aussi.
- L'installeur CM4 clone le dépôt GitHub `elkir0/asterisk-chan-quectel`, pas Forgejo, et épingle le commit
  `d5704e7`. Un nouveau commit n'y arrive qu'en changeant l'épingle dans `homenichat-serv` :
  `scripts/install-cm4.sh`, `scripts/install/04-install-chan-quectel.sh` et
  `test/ec25-chan-quectel-uac-patch.test.js`.

## Tests et compilation

```bash
# partout, Mac compris ; sur main seulement
for t in test/homenichat-*.test.js; do node "$t" || break; done

# Linux, avec asterisk-dev, libasound2-dev et libsqlite3-dev
cmake -P make-build-dir.cmake && cmake -P build-chan-quectel.cmake   # -> build/src/chan_quectel.so
```

- Les tests node cherchent des motifs dans le texte des `.c` : ils ne prouvent ni la compilation ni
  l'audio, et renommer une fonction les casse. La CI ne les lance pas.
- La CI vérifie `src/` avec clang-format 18 avant de compiler.

## Pièges

- UAC : les flux ALSA de capture et de lecture sont volontairement séparés (pas de `snd_pcm_link`), et le
  timer ne fait que réveiller le canal. Lire `HOMENICHAT.md` avant de toucher à `channel_read_uac`,
  `channel_write_uac`, `uac_reset_call_audio` ou `src/ptime-config.h.in`.
- Les correctifs de fin d'appel (`1115a61`, `d30d7bc`, `d5704e7`) ne sont pas dans `HOMENICHAT.md` ; tout
  l'écart avec l'amont se lit par `git diff 625ac2b main -- src`.
- Sur `main`, `quectel show device state <modem>` peut faire tomber Asterisk tant que le modem n'a
  annoncé aucun réseau, sans SIM par exemple (lecture hors tableau dans `enum2str_def`, corrigée par
  `0e95a27` sur l'autre branche). Utiliser `quectel show devices`.
- Pas de commande AT directe sur le port série pendant qu'Asterisk tient le modem, ni de rechargement du
  module pendant un appel. Installer un nouveau module sur une box de production est une décision du propriétaire.
