# Production Priporočila

## Kontekst

Obstoječi pipeline je primeren za osebno / domačo rabo: zgradi sliko in preveri health endpoint. Ko na servisu dela več ljudi in teče v produkcijskem okolju, kjer so varnost, zanesljivost in sledljivost ključne, je potrebnih več prilagoditev.

---

## 1. Varnost (Security)

### Skeniranje ranljivosti
- Dodaj **Trivy** korak v CI pred pushom slike:
  ```yaml
  - name: Scan image
    uses: aquasecurity/trivy-action@master
    with:
      image-ref: ghcr.io/mhlyak-nlb-org/dummy-service:${{ steps.version.outputs.version }}
      exit-code: 1
      severity: CRITICAL,HIGH
  ```
- Ob odkritih kritičnih ranljivostih CI job pade in slika se ne naloži.

### Podpisovanje slik (Supply Chain)
- Uporabi **cosign** za podpisovanje Docker slik in generacijo SBOM (Software Bill of Materials).
- Preveri podpis pred deploymentom.

### Secrets Management
- Nikoli ne shranjuj skrivnosti v kodi ali Docker sliki.
- Produkcijsko okolje: HashiCorp Vault, AWS Secrets Manager ali podobno. GitHub Secrets samo za CI/CD.
- Redno rotiraj dostopne žetone.

### Minimalna površina napada
- Kontejner že teče kot ne-root (`appuser`) – ohranjaj to.
- Dodaj `read_only: true` in `security_opt: [no-new-privileges:true]` v docker-compose za produkcijo.
- Razmisli o distroless ali scratch bazni sliki za minimalni OS footprint.

### Branch Protection
- Zahtevaj PR reviews (vsaj 1–2 approvers) pred merganjem v `main`.
- Zahtevaj uspešen CI status check pred merganjem.
- Onemogoči direktne pushe v `main`.
- Zahtevaj podpisane commite (GPG / Sigstore).

---

## 2. Zanesljivost (Reliability)

### Verzioniranje
- Zamenjaj SHA tage z **semantičnim verzioniranjem** (npr. `v1.2.3`) z uporabo git tagov ali conventional commits + automated release tools (Release Please, semantic-release).
- Vedno ohranjaj `latest` tag samo za produkcijsko stabilno verzijo.

### Multi-environment Pipeline
```
dev branch → build → deploy dev
main branch → build → deploy staging → manual approve → deploy prod
```
- Uporabi GitHub Environments z `required_reviewers` za produkcijski deployment.

### Rollback Strategija
- Imej dokumentiran postopek za rollback na prejšnjo verzijo slike.
- V Kubernetes: `kubectl rollout undo deployment/dummy-service`.

### Resource Limits
- Definiraj CPU in memory limite v docker-compose / Kubernetes, da en servis ne vpliva na druge:
  ```yaml
  deploy:
    resources:
      limits:
        cpus: '0.5'
        memory: 128M
  ```

### Health Probes (Kubernetes)
- Ločeni `livenessProbe` in `readinessProbe` endpointi – `/health` za readiness, ločen `/live` za liveness, da se izogneš nepotrebnim restarti pod obremenitvijo.

---

## 3. Sledljivost (Traceability)

### Image Labels
- Dodaj build metadata v Docker image:
  ```dockerfile
  LABEL org.opencontainers.image.revision="${GIT_SHA}" \
        org.opencontainers.image.created="${BUILD_DATE}" \
        org.opencontainers.image.source="https://github.com/mhlyak-nlb-org/dummy-service"
  ```

### Centraliziran Logging
- Zberi logove iz kontejnerjev v centraliziran sistem (ELK stack, Grafana Loki, Datadog).
- Strukturirani JSON logi z requestom, statusom, latency in trace ID.

### Audit Trail
- Beeleži vse deployment evente: kdo je deployil, kdaj, katero verzijo.
- GitHub Deployments API za sledenje deploymentom.

### CHANGELOG
- Avtomatiziraj generacijo CHANGELOG iz conventional commits.

---

## 4. Razvojna Izkušnja (DX)

### Pre-commit Hooks
- Obvezni pred vsakim commitom: linting (`ruff`), type checking (`mypy`), unit testi.
- Konfiguracija v `.pre-commit-config.yaml`.

### Avtomatizirane Security Posodobitve
- Omogoči **Dependabot** za avtomatske PR-je ob posodobitvah odvisnosti.
- Redno pregleduj in posodabljaj bazno Docker sliko.

### CODEOWNERS
- Dodaj `.github/CODEOWNERS` za avtomatsko dodeljevanje reviewerjev glede na področje kode.

### Testi
- Dodaj unit teste za aplikacijsko logiko.
- Integracijski testi v CI z izoliranim Docker okoljem (kot obstoječi `integration-test` job).
- Code coverage reporting.

---

## Povzetek prioritet

| Prioriteta | Ukrep |
|---|---|
| Visoka | Branch protection + required reviews |
| Visoka | Vulnerability scanning (Trivy) v CI |
| Visoka | Secrets management (ne v kodi) |
| Srednja | Semantično verzioniranje |
| Srednja | Multi-environment pipeline z manual approve |
| Srednja | Strukturirani logi + centraliziran logging |
| Nizka | Podpisovanje slik (cosign) |
| Nizka | SBOM generacija |
