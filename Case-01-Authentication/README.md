## Étape 1 — Analyse initiale du log

J'ai commencé par analyser un événement Windows **Event ID 4625**, correspondant à un échec d'authentification.

Mon premier objectif était de comprendre ce qui s'était passé, sans considérer immédiatement cet événement comme une attaque.

Pour cela, j'ai identifié les informations importantes du log (*pivots*) afin de répondre aux questions suivantes :

| Question | Informations identifiées |
|---|---|
| **Qui ?** | USER-01 |
| **Quoi ?** | Échec d'authentification — Event ID 4625 |
| **Où ?** | HOST-01 |
| **Quand ?** | 09/09/2020 à 13:18:23 |
| **Comment ?** | LogonType 2 — connexion interactive, processus associé : chrome.exe |

J'ai également identifié deux codes :

- **Status 0xC000006D :** échec d'authentification.
- **SubStatus 0xC000006A :** mot de passe incorrect.

À ce stade, je ne peux pas affirmer qu'il s'agit d'une activité malveillante.

**Prochaine étape :** rechercher d'autres événements liés à cet utilisateur et à cette machine pour comprendre le contexte.

---

### Confidentialité et sécurité

Les noms d'utilisateurs, les noms de machines et certains identifiants présents dans les logs ont été anonymisés pour des raisons de confidentialité et de sécurité.

Les valeurs **USER-01** et **HOST-01** sont des identifiants fictifs utilisés de manière cohérente dans ce rapport.

Les informations techniques nécessaires à la compréhension de l'investigation ont été conservées.
