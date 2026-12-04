# NIGHTTRACE Security Intelligence

**Agencia de ingeniería e investigación en seguridad defensiva fundada por Javier Astaroth**  
Cuenta principal del fundador (en revisión / apelación): [@javier20dev25](https://github.com/javier20dev25)

> [!WARNING]
> **Estado de Sentinel Cloud:** El servicio web **Sentinel Cloud** se encuentra temporalmente fuera de uso debido a la suspensión actual de la cuenta `javier20dev25` en GitHub (de la cual dependen sus integraciones y repositorios en producción).  
> Mientras se resuelve la revisión de la cuenta, todas nuestras herramientas **local-first** siguen operativas de forma independiente en esta cuenta (`nighttracesec`).

---

## Sobre el Fundador

Soy **Javier Astaroth**, fundador e investigador principal de **NIGHTTRACE Security Intelligence** e inspector de aduanas en Nicaragua. Diseño infraestructura determinista y *fail-closed* para seguridad de cadena de suministro, criptografía híbrida post-cuántica, telemetría eBPF en tiempo de ejecución y gobernanza de agentes de IA.

- **Contacto de la agencia:** `nighttracesec@gmail.com`
- **Correo personal:** `sleytherjavier2025@gmail.com`
- **Sitio web:** [sentinel-psi-nine.vercel.app/nighttrace](https://sentinel-psi-nine.vercel.app/nighttrace)

---

## Herramientas Local-First Disponibles

| Herramienta | Propósito | Enfoque técnico |
|---|---|---|
| **[Sigweld](https://github.com/nighttracesec/sigweld)** | Confianza criptográfica híbrida post-cuántica | `Ed25519 + ML-DSA-65/87` (FIPS 204), `ReplayGuard`, Gatekeeper K8s/HTTP, Crypto-Agility Vault, Merkle Landmarks, `RevocationSMT`, `sigweld-threshold/v1` y `sigweld-zk/v1` (experimental) |
| **[NOARTEX](https://github.com/nighttracesec/NOARTEX)** | Gobernanza defensiva para agentes de IA | Plano de control fail-closed (R0–R3), bus de eventos, streaming eBPF, contención con rollback verificado |
| **[Sentinel CLI](https://github.com/nighttracesec/sentinel-cli)** | Auditoría local SAST y supply-chain en CI | Análisis de código, dependencias, workflows y builds sin cuenta obligatoria |
| **[Sentinel Audit](https://github.com/nighttracesec/sentinel-audit)** | Orquestación de auditores con evidencia | Cobertura y trazabilidad determinista con adjudicación humana |
| **[Sentinel Oracle](https://github.com/nighttracesec/sentinel-oracle)** | Autorización física de merges | Firmas WebAuthn/FIDO2 con separación de autoridad |
| **[Sentinel Runtime](https://github.com/nighttracesec/sentinel-runtime)** | Telemetría Linux/Kubernetes | Correlación de procesos eBPF (Tetragon), `sentinel-runtime-incident-v1` y cadena de custodia SQLite |
| **Sentinel Benchmark & Decoys** | Evaluación empírica de escáneres | 50 vectores de evasión en 10 categorías y laboratorio de canarios sintéticos |

---

## Contribuciones Aceptadas en Proyectos Externos

Pull requests abiertos desde `@javier20dev25` y **fusionados** en repositorios de terceros (excluyendo repositorios propios):

- **[punkpeye/fastmcp#303](https://github.com/punkpeye/fastmcp/pull/303)** — Recomendaciones de hardening de CI/CD.
- **[deepzz0/awesome-fido2#1](https://github.com/deepzz0/awesome-fido2/pull/1)** — Inclusión de Sentinel Oracle en el catálogo oficial de la comunidad FIDO2.

*(Nota: debido a la suspensión actual de `@javier20dev25`, GitHub oculta temporalmente en su API/índice de búsqueda el listado histórico de PRs de esa cuenta.)*

---

## Stack Tecnológico y Métricas

| Dominio | Tecnologías principales |
|---|---|
| Criptografía & PQC | Node.js `node:crypto` (OpenSSL 3.5 ML-DSA), `@noble/post-quantum`, Ed25519, RFC 8785 JCS, Sparse Merkle Trees, ProVerif |
| Runtime & Cloud-Native | TypeScript, Next.js, Kubernetes `ValidatingAdmissionWebhook`, eBPF / Tetragon, SQLite |
| CLI & Automatización | Node.js ESM, Python, PowerShell, GitHub Actions |

<p>
  <a href="https://github.com/nighttracesec">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=nighttracesec&theme=transparent" alt="Estadísticas de nighttracesec" height="160" />
  </a>
  <a href="https://github.com/nighttracesec">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=nighttracesec&theme=transparent" alt="Lenguajes en nighttracesec" height="160" />
  </a>
</p>
