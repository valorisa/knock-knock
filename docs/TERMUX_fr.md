# Knock-Knock sur Termux (Android)

Procédure testée pour exécuter le monitor et plusieurs honeypots sans root.

## 1. Prérequis
- Dépôt dans `~/Projets/knock-knock`, environnement virtuel actif :
  `source .venv/bin/activate`
- Redis installé (`pkg install redis`), puis démarré en arrière-plan :
  `redis-server --daemonize yes` ; test : `redis-cli ping` doit répondre `PONG`.

## 2. Bases GeoIP (MaxMind GeoLite gratuit)
1. Créer un compte MaxMind et activer GeoLite.
2. Télécharger `GeoLite2-City` et `GeoLite2-ASN` (archives `.tar.gz`).
3. Extraire les fichiers `.mmdb` vers `~/geoip/`.
4. Vérifier :
   ```bash
   python -c "
   import geoip2.database as g, os
   p=os.path.expanduser('~/geoip/')
   c=g.Reader(p+'GeoLite2-City.mmdb').city('8.8.8.8')
   a=g.Reader(p+'GeoLite2-ASN.mmdb').asn('8.8.8.8')
   print(c.country.name, c.city.name, a.autonomous_system_number, a.autonomous_system_organization)
   "
   ```
   Résultat attendu : `United States None 15169 Google LLC`.
   Les adresses locales (`127.0.0.1`) restent « Unknown » : c'est normal.

## 3. Chemins GeoIP propres à Termux
Les chemins de `monitor.py` sont modifiés vers
`/data/data/com.termux/files/home/geoip/...` dans un commit local sur la
branche `local/termux`. Ne pas publier ce commit sur `master`.

## 4. Ports sans root (supérieurs à 1024)
| Protocole | Réglage |
|---|---|
| HTTP, FTP, TNET, SMTP, MQTT, NRED, SIP | token `PROTO:port` dans `ENABLED_PROTOCOLS` |
| SSH | variable `SSH_PORT` en plus du token |
| SMB | variable `SMB_PORT` |
| SNMP | variable `SNMP_PORT` ou `--port` |

Exemple testé :
```bash
SSH_PORT=2222 ENABLED_PROTOCOLS="SSH:2222,HTTP:8080,MQTT:1883,NRED:1880" python monitor.py
```

## 5. Tests
- HTTP : `curl -i http://127.0.0.1:8080/` renvoie 200 et la page `It works!`.
- SSH : `ssh -p 2222 -o StrictHostKeyChecking=no test@127.0.0.1`
  puis saisir un mot de passe ; le monitor affiche le knock.
- Détails des knocks : lancer avec `TRACE_KNOCK=verbose`.
- Garder un seul monitor actif (sinon le port est déjà pris).

## 6. Arrêt
`Ctrl+C` dans le terminal du monitor ; `redis-cli shutdown nosave` pour Redis.

## 7. Dépôt
`origin` pointe vers le projet d'origine (push refusé, 403). Pousser vers
le fork : `git push fork master`.

## 8. Redémarrage rapide (nouvelle session)
```bash
cd ~/Projets/knock-knock
git switch local/termux
source .venv/bin/activate
redis-cli ping || redis-server --daemonize yes
SSH_PORT=2222 ENABLED_PROTOCOLS="SSH:2222,HTTP:8080,MQTT:1883,NRED:1880" python monitor.py
```
Un seul monitor doit tourner à la fois. Pour le documenter sur `master`,
committer d'abord sur `master`, puis `git push fork master`.
