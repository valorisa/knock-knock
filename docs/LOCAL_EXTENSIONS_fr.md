# Extension locale pour Knock-Knock : ajouter un protocole

Guide pratique pour ajouter un protocole honeypot **local/privé** à
[Knock-Knock](https://github.com/djkurlander/knock-knock) (v3.x) sans modifier
les fichiers suivis par git. Il résume `docs/HOW_TO_ADD_A_PROTOCOL.md`.

## Principe

Un protocole local = **deux pièces** :

1. un **script honeypot** qui écrit une ligne JSON sur stdout à chaque tentative ;
2. un fichier **`extensions.py`** (racine du dépôt, ignoré par git) qui déclare
   le protocole via `ProtocolDefinition`.

Les modifications survivent donc à un `git pull`.

## Choisir un ID

| Type de protocole | Plage d'ID |
|---|---|
| Intégrés (upstream) | 0-999 |
| Locaux/privés | **1000-9999** |

Ne réutilisez jamais un ID après avoir enregistré des données : il est stocké
dans les tables SQLite.

## 1. Écrire le honeypot

Le script émet une ligne JSON par tentative :

```json
{
  "type": "KNOCK",
  "proto": "XTEST",
  "ip": "203.0.113.10",
  "xtest_port": 12345,
  "xtest_action": "probe",
  "xtest_detail": "hello",
  "display_format": "probe"
}
```

Champs obligatoires : `type` (`"KNOCK"`), `proto` (MAJUSCULES), `ip`.
Utilisez `user` / `pass` pour des identifiants, et un préfixe (`xtest_`) pour
les détails propres au protocole.

### Exemple minimal (`honeypots/xtest_honeypot.py`)

```python
import json, socket, sys, os

port = int(sys.argv[sys.argv.index("--port") + 1]) if "--port" in sys.argv else 12345
proto = os.environ.get("KNOCK_PROTO", "XTEST")

srv = socket.socket()
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind(("0.0.0.0", port))
srv.listen(50)

while True:
    conn, (ip, src_port) = srv.accept()
    try:
        conn.settimeout(3)
        data = conn.recv(256).decode(errors="replace").strip()
        print(json.dumps({
            "type": "KNOCK", "proto": proto, "ip": ip,
            "xtest_port": src_port,
            "xtest_action": "probe",
            "xtest_detail": data[:200],
            "display_format": "probe",
        }), flush=True)
    except Exception:
        pass
    finally:
        conn.close()
```

> Raccourci : les honeypots MQTT et Node-RED acceptent `KNOCK_PROTO` pour
> changer le nom de protocole émis :
> `KNOCK_PROTO=XTEST python honeypots/mqtt_honeypot.py --port 12345`

## 2. Déclarer le protocole (`extensions.py`)

```python
from protocol_api import Column, DisplayField, ProtocolDefinition

EXTENSIONS = [
    ProtocolDefinition(
        name="XTEST",
        proto_id=1000,
        badge="XT",
        badge_color="#7cc7ff",
        ui_order=1000,
        honeypot_script="honeypots/xtest_honeypot.py",
        honeypot_env={"KNOCK_PROTO": "XTEST"},
        default_enabled_entries=["XTEST:12345"],
        supports_user_panel=True,
        supports_pass_panel=True,
        knock_table="knocks_xtest",
        columns=[
            Column("username", "TEXT"),
            Column("password", "TEXT"),
            Column("xtest_port", "INTEGER"),
            Column("xtest_action", "TEXT"),
            Column("xtest_detail", "TEXT"),
        ],
        passthrough_prefixes=["xtest_"],
        display_fields=[
            DisplayField("xtest_action", "Action"),
            DisplayField("xtest_detail", "Detail"),
        ],
        display_formats={
            "probe": [[
                {"label": "action", "value_key": "xtest_action"},
                {"label": "detail", "value_key": "xtest_detail", "format": "truncate"},
            ]],
        },
        default_display_format="probe",
    ),
]
```

Redémarrez **monitor et web** après chaque modification.

## Activer le protocole

```bash
ENABLED_PROTOCOLS=XTEST:12345 python monitor.py --save-knocks ALL
```

Syntaxe : `PROTO[:PORT[:OPTION...]]`. Les options doivent être déclarées dans
la définition (`option_args`, `option_env`) ; les fragments shell bruts sont
refusés.

## Mapping base de données

- Le monitor gère les colonnes communes (ID, horodatage, IP, pays, FAI, ASN, source).
- Vous ne déclarez que les colonnes propres au protocole.
- Un champ JSON se mappe sur la colonne **de même nom**. Seul alias :
  `username` ← `user`, `password` ← `pass`.
- Le schéma est créé de façon **additive** au démarrage. Renommages, changements
  de type, suppressions et backfills exigent une migration explicite, monitor arrêté.

## Affichage navigateur

- `display_fields` pour les cas simples ; `display_formats` pour les mises en page répétées.
- Clés d'un champ : `label`, `value`, `value_key`, `format`, `max_len`, `flag_key`.
- Formats : `boolean`, `truncate`, `list`, `username`, `password`.
- N'envoyez **pas de HTML** : tout est échappé côté navigateur.
- Priorité de rendu : `display_lines` > `display_format` du knock >
  `default_display_format` > `display_fields` > identifiants.

## Passthrough

Seuls les champs déclarés atteignent Redis/WebSocket :

```python
passthrough_prefixes=["xtest_"]
# ou, pour un champ précis :
# from protocol_api import PassthroughField
# passthrough_fields=[PassthroughField("xtest_body", sanitizer="body", max_len=2000)]
```

Plafonnez les gros champs avec `max_len`.

## Hooks et tables annexes (cas avancés)

À n'utiliser que si le déclaratif ne suffit pas :

```python
ProtocolDefinition(
    name="XTEST",
    process_knock="protocols.xtest:process_knock",
    db_update="protocols.xtest:db_update",
    after_save="protocols.xtest:after_save",
)
```

- `process_knock(knock, context)` : retourne le knock modifié ou `None` pour l'ignorer.
- `db_update(data, cursor, context)` : tables annexes, dans le writer DB asynchrone.
  Utilisez le curseur fourni, n'ouvrez jamais une autre connexion SQLite.
- `after_save(knock, package, context)` : enrichissement avant publication Redis/WebSocket.
- Déclarez les tables annexes avec `extra_tables=[TableDefinition(...)]`.

## Modifier un protocole existant

```python
from protocol_api import ProtocolOverride

EXTENSIONS = []
OVERRIDES = [
    ProtocolOverride(
        name="SIP",
        honeypot_script="/opt/knock-knock-local/honeypots/sip_honeypot.py",
    ),
]
```

Modifiables : `honeypot_script`, `badge`, `badge_color`, `ui_order`,
`display_fields`, `display_formats` (fusionné), `display_format_field`,
`default_display_format`. Non modifiables : `proto_id`, `columns`,
`knock_table`, hooks, mappings d'options.

## Validation au démarrage

Erreurs fréquentes : ID hors de la plage 1000 à 9999, nom ou ID en double, noms de
table/colonne dangereux, script honeypot introuvable, clé ou format
d'affichage non supporté, `max_len` invalide, `default_display_format`
inexistant, sanitizer inconnu.

## Test de fumée

```bash
mkdir -p /tmp/kk-xtest-smoke
DB_DIR=/tmp/kk-xtest-smoke REDIS_DB=15 \
  ENABLED_PROTOCOLS=XTEST:12345 \
  python monitor.py --save-knocks ALL
```

Dans un autre terminal, déclenchez le honeypot (par exemple
`echo hello | nc 127.0.0.1 12345`), puis vérifiez :

```bash
redis-cli -n 15 get knock:config:enabled_protocols
redis-cli -n 15 get knock:config:protocol_meta
redis-cli -n 15 lrange knock:recent 0 3
sqlite3 /tmp/kk-xtest-smoke/knock_knock.db ".tables"
```

Attendu : protocole listé, métadonnées (couleur, badge, affichage), payload
Redis avec les champs du protocole, table `knocks_xtest` présente. Lancez
ensuite le web et contrôlez filtre, badge, ligne du flux et détails.

## Sécurité

Un honeypot attire du trafic hostile par conception : déployez-le sur un
serveur dédié, n'exposez jamais SQLite ni Redis au réseau, et ne donnez
jamais de shell ni d'accès réel aux attaquants.
