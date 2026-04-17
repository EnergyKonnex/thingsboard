# ThingsBoard Upgrade Guide

Dit document beschrijft hoe je de EnergyKonnex ThingsBoard-fork (`energykonnex-4.3`) upgradet naar een nieuwe upstream release.

## Overzicht

EnergyKonnex onderhoud een fork van [thingsboard/thingsboard](https://github.com/thingsboard/thingsboard) met custom branding. Bij een nieuwe ThingsBoard release rebasen we onze patches op de nieuwe versie, bouwen we Docker images, en deployen we via Helm.

**Belangrijk — upgrade-volgorde:**
ThingsBoard releases bevatten database-migraties die sequentieel uitgevoerd moeten worden. Je kunt **geen versies overslaan**. Als er tussenliggende releases zijn (bijv. 4.2.x → 4.3.0 → 4.3.1), moet elke versie doorlopen worden voor de DB-migraties. De tussenliggende stappen kunnen met officiële ThingsBoard Docker images (geen custom fork nodig). Alleen de laatste stap gebruikt onze custom fork.

**Uitzondering — patch releases binnen dezelfde minor:**
Patch releases (bijv. 4.3.0.1 → 4.3.1 → 4.3.1.1) delen hetzelfde DB-schema. Hiervoor is **geen `UPGRADE_TB=true` nodig**. Je kunt direct de nieuwe image deployen zonder migratie-stap.

## Huidige setup

| Component | Waarde |
|---|---|
| Fork repo | `git@github.com:EneregyKonnex/thingsboard.git` |
| Branch | `energykonnex-4.3` (gebaseerd op `release-4.3`) |
| Upstream | `git@github.com:thingsboard/thingsboard.git` |
| Docker registry | `docker.local.energykonnex.energy/energykonnex/` |
| Helm chart | Community chart `thingsboard-cluster-betta` |
| Helm namespace | `ek` |
| kubectl context | `eklab` (ALTIJD expliciet meegeven!) |

## Custom patches

Deze patches moeten behouden blijven bij elke upgrade:

1. **EnergyKonnex branding** — Logo, favicon, e-mail templates, UI-teksten
   - `ui-ngx/src/assets/logo_title_white.png`
   - `ui-ngx/src/thingsboard.ico`
   - `ui-ngx/src/app/shared/components/logo.component.ts`
   - `ui-ngx/src/app/modules/home/home.component.ts` + `.scss`
   - `ui-ngx/src/environments/environment.ts` + `environment.prod.ts`
   - `ui-ngx/src/index.html`
   - `application/src/main/resources/templates/*.ftl` (e-mail templates)
   - `application/src/main/resources/i18n/messages.properties`

> **Tip:** Na elke upgrade, controleer of upstream patches heeft overgenomen die onze customizations overbodig maken.

## Stap 1 — Upgrade-pad bepalen

### Upstream fetchen

```bash
cd thingsboard

# Upstream remote configureren (eenmalig)
git remote add upstream git@github.com:thingsboard/thingsboard.git

git fetch upstream --tags
```

### Beschikbare releases bekijken

```bash
# Tags in de 4.3.x reeks
git tag -l 'v4.3*' | sort -V

# Versie van de upstream release-4.3 branch
git show upstream/release-4.3:pom.xml | grep '<version>' | head -1
```

### Upgrade-pad vastleggen

Lijst alle versies op tussen je huidige en de doelversie. Voorbeeld:

| Stap | Versie | Image | Migratie nodig? |
|------|--------|-------|-----------------|
| 1 | 4.3.1.1 | `docker.local.energykonnex.energy/energykonnex/tb-node:4.3.1.1` | Nee (patch) |

> **Let op:** Bij cross-minor upgrades (bijv. 4.3.x → 4.4.x) zijn tussenliggende migraties met officiële Docker images nodig. Zie "Stap 4 — Tussenliggende DB-migraties" hieronder.

### TB Edge compatibiliteit

**Belangrijk:** Er draaien TB Edge devices (momenteel 4.0.1EDGE). Controleer vóór elke server-upgrade de [Edge compatibility matrix](https://thingsboard.io/docs/edge/releases/releases-table/) om te verifiëren dat de nieuwe server-versie compatible is met de draaiende Edge-versie.

## Stap 2 — Custom fork bouwen (kan parallel met stap 3)

### Rebase op nieuwe versie

**Patch upgrade** (bijv. 4.3.0.1 → 4.3.1.1) — blijft op dezelfde branch:

```bash
git checkout energykonnex-4.3
git rebase upstream/release-4.3
```

**Minor/major upgrade** (bijv. 4.3 → 4.4) — nieuwe branch:

```bash
git checkout energykonnex-4.3
git checkout -b energykonnex-4.4
git rebase upstream/release-4.4
```

### Conflicts oplossen

Verwacht conflicts in:
- Branding-bestanden (logo, e-mail templates, UI-componenten)
- `README.md` / `build.sh` — als upstream deze heeft aangepast

Bij elk conflict:
1. Bekijk of upstream onze wijziging heeft overgenomen → dan de upstream versie accepteren
2. Zo niet → onze patch opnieuw toepassen bovenop de upstream code
3. `git rebase --continue` na elk opgelost conflict

### Versie controleren

```bash
grep '<version>' pom.xml | head -1
```

De versie wordt bepaald door upstream (bijv. `4.3.1.1`). Pas deze **niet** handmatig aan.

### Bouwen

**Vereist: Java 17** — Gradle 7.3.3 (gebruikt door de packaging modules) is niet compatible met Java 21+. Gebruik SDKMAN om te switchen:

```bash
sdk use java 17.0.13-tem
```

Bouw alleen de modules die we nodig hebben (`tb-node` en `web-ui`):

```bash
./build.sh msa/web-ui,msa/tb-node
```

Dit bouwt Docker images lokaal als `thingsboard/tb-node:<versie>` en `thingsboard/tb-web-ui:<versie>`.

> **Let op:** Een volledige build (`./build.sh` zonder argument) kan falen op `js-executor` en `monitoring` modules door Gradle-incompatibiliteit. Die modules gebruiken we niet (we draaien de officiële Docker Hub images ervoor).

### Docker images taggen en pushen

```bash
VERSION=$(grep '<version>' pom.xml | head -1 | sed 's/.*<version>\(.*\)<\/version>.*/\1/')

docker tag thingsboard/tb-node:$VERSION docker.local.energykonnex.energy/energykonnex/tb-node:$VERSION
docker tag thingsboard/tb-web-ui:$VERSION docker.local.energykonnex.energy/energykonnex/tb-web-ui:$VERSION

docker push docker.local.energykonnex.energy/energykonnex/tb-node:$VERSION
docker push docker.local.energykonnex.energy/energykonnex/tb-web-ui:$VERSION
```

## Stap 3 — Database backup

**Altijd** een database backup maken vóór de eerste DB-migratie.

PostgreSQL draait extern (niet in k8s) op `192.168.2.241`:

```bash
ssh simon@192.168.2.241 "PGPASSWORD=thingsboard pg_dump -h localhost -U thingsboard -d thingsboard -F c -f /tmp/thingsboard_backup_pre_upgrade_$(date +%Y%m%d_%H%M%S).dump"
```

> Bij patch releases binnen dezelfde minor is een backup minder kritiek (geen schema-wijzigingen), maar het is altijd goed om er een te hebben.

## Stap 4 — Tussenliggende DB-migraties (alleen bij cross-minor upgrades)

**Sla deze stap over bij patch releases** (bijv. 4.3.0.1 → 4.3.1.1). Patch releases delen hetzelfde DB-schema.

Voor cross-minor upgrades (bijv. 4.3.x → 4.4.x), herhaal per tussenliggende versie:

### 4a. values.yaml aanpassen voor migratie

```yaml
global:
  tag: "<TUSSENVERSIE>"

node:
  customEnv:
    UPGRADE_TB: "true"
    FROM_VERSION: "<HUIDIGE_VERSIE>"
```

### 4b. Deployen met officieel image

```bash
cd lab-infra/apps/helm/thingsboard
helm -n ek upgrade thingsboard thingsboard-cluster-betta/thingsboard-cluster \
  -f values.yaml --kube-context eklab
```

### 4c. Migratie volgen

```bash
kubectl logs -n ek thingsboard-core-0 --context eklab --tail=200 -f
```

Wacht tot de migratie succesvol afrondt. De pod stopt daarna (exit 0) — dit is verwacht gedrag.

### 4d. Upgrade flags resetten

Zet `UPGRADE_TB` terug naar `"false"` en `FROM_VERSION` naar de nieuwe versie in `values.yaml`, dan opnieuw deployen:

```bash
helm -n ek upgrade thingsboard thingsboard-cluster-betta/thingsboard-cluster \
  -f values.yaml --kube-context eklab
```

Wacht tot alle pods stabiel draaien voordat je doorgaat naar de volgende versie.

## Stap 5 — Finale versie deployen

### values.yaml updaten

```yaml
global:
  tag: "<DOELVERSIE>"

node:
  customEnv:
    UPGRADE_TB: "false"          # "true" alleen bij cross-minor upgrade
    FROM_VERSION: "<DOELVERSIE>"

web:
  image:
    repository: "docker.local.energykonnex.energy/energykonnex/tb-web-ui"
    tag: "<DOELVERSIE>"
```

> Bij een cross-minor upgrade zet `UPGRADE_TB: "true"` en `FROM_VERSION` naar de laatste tussenversie. Na migratie weer op `"false"` zetten.

### Deployen

```bash
cd lab-infra/apps/helm/thingsboard
helm -n ek upgrade thingsboard thingsboard-cluster-betta/thingsboard-cluster \
  -f values.yaml --kube-context eklab
```

### Rollout volgen

```bash
kubectl get pods -n ek --context eklab | grep thingsboard
kubectl logs -n ek thingsboard-core-0 --context eklab --tail=100 -f
```

## Stap 6 — Verificatie

1. Controleer of de UI bereikbaar is op `https://dashboard.energykonnex.energy`
2. Controleer of de juiste versie getoond wordt (rechtsonder in de UI)
3. Controleer of de EnergyKonnex branding zichtbaar is (logo, favicon)
4. Test of bestaande dashboards correct laden
5. Controleer logs op errors:
   ```bash
   kubectl logs -n ek --context eklab -l app=thingsboard-core --tail=100
   ```

## Stap 7 — Afronden

```bash
# Push de gerebaste fork-branch naar origin
cd thingsboard
git push origin energykonnex-4.3 --force-with-lease

# Bij een minor/major upgrade: push de nieuwe branch
git push origin energykonnex-4.4 -u
```

Commit de `values.yaml` wijzigingen in `lab-infra`.

## Checklist

### Voorbereiding
- [ ] Upstream remote geconfigureerd
- [ ] `git fetch upstream --tags`
- [ ] Release notes gelezen voor alle tussenliggende versies
- [ ] Upgrade-pad vastgelegd
- [ ] TB Edge compatibiliteit gecontroleerd
- [ ] Gecontroleerd of upstream onze customizations heeft overgenomen

### Custom fork bouwen
- [ ] Rebase op nieuwe versie (conflicts opgelost)
- [ ] Branding-patches nog intact
- [ ] Gebouwd met `./build.sh msa/web-ui,msa/tb-node`
- [ ] Docker images getagd en gepusht naar `docker.local.energykonnex.energy`

### Database
- [ ] Database backup gemaakt (bij cross-minor upgrade)

### Tussenliggende migraties (alleen cross-minor)
- [ ] Per tussenversie: officieel TB image ingesteld
- [ ] Per tussenversie: `UPGRADE_TB=true` + juiste `FROM_VERSION`
- [ ] Per tussenversie: migratie succesvol afgerond in logs
- [ ] Per tussenversie: `UPGRADE_TB=false` teruggezet, pods stabiel

### Finale deployment
- [ ] Custom fork images ingesteld in `values.yaml`
- [ ] Migratie uitgevoerd (bij cross-minor) of overgeslagen (bij patch)
- [ ] UI bereikbaar + juiste versie + branding zichtbaar
- [ ] Dashboards laden correct
- [ ] Fork-branch gepusht naar origin
- [ ] `values.yaml` wijzigingen gecommit in lab-infra
