# NIGHTTRACE Security Intelligence

<p align="center">
  <img src="assets/nighttrace-profile-banner.jpg" alt="NIGHTTRACE Security Intelligence banner" width="800" />
</p>

**Agencia de ingeniería e investigación en seguridad defensiva fundada por Javier Astaroth**<br>
Cuenta principal del fundador (en revisión / apelación): [@javier20dev25](https://github.com/javier20dev25)

> [!WARNING]
> **Estado de Sentinel Cloud:** El servicio web **Sentinel Cloud** se encuentra temporalmente fuera de uso debido a la suspensión actual de la cuenta `javier20dev25` en GitHub (de la cual dependen sus integraciones y repositorios en producción).<br>
> Mientras se resuelve la revisión de la cuenta, todas nuestras herramientas **local-first** siguen operativas de forma independiente en esta cuenta (`nighttracesec`).

---

## Procedencia de los repositorios

Los repositorios de esta organización se publicaron originalmente bajo el perfil personal [@javier20dev25](https://github.com/javier20dev25). Tras la suspensión de esa cuenta, el código, el historial y los artefactos se mantienen en [@nighttracesec](https://github.com/nighttracesec). La fuente canónica vigente es esta organización; los remotos o enlaces antiguos que apunten a `javier20dev25` se conservan solo como referencia histórica.

Los tags y releases de `nighttracesec` identifican el estado publicado de cada repositorio. No se reescribió el historial de commits.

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
| **[Sentinel Benchmark](https://github.com/nighttracesec/sentinel-benchmark)** | Evaluación empírica de escáneres | 50 vectores de evasión en 10 categorías |
| **[Q-AUDIT](https://github.com/nighttracesec/Q-AUDIT)** | Evaluación de preparación postcuántica | Inventario estático local, sistemas propios locales/on-prem y evidencia de proveedores; propone planes y pruebas, no certifica ni inspecciona servicios en vivo |

---

## Auditorías de repositorios (a solicitud)

Aplicamos el mismo flujo de auditoría que usamos en nuestros propios repositorios a un repositorio externo, con alcance acordado por escrito. No es un escaneo automático: cada etapa registra qué se ejecutó, qué quedó fuera y con qué evidencia. El flujo combina análisis estático, verificación de cobertura, contención de ejecución y atestación criptográfica:

```mermaid
flowchart LR
    Repo["Repositorio objetivo\n(código, dependencias, CI/CD)"] --> S1["1. Sentinel CLI\nSAST, secretos, supply-chain\ny workflows GitHub Actions"]
    S1 --> S2["2. Sentinel Audit\nRegistro de cobertura real\ny adjudicación humana de hallazgos"]
    S2 --> S3["3. NOARTEX + Sentinel Runtime\nEjecución aislada de pruebas\ny telemetría eBPF / rollback"]
    S3 --> S4["4. Sigweld + Sentinel Oracle\nAtestación híbrida Ed25519 + ML-DSA\ny autorización de cambios"]
```

1. **Detección determinista (`Sentinel CLI`):** Escaneo local de código fuente, árbol de dependencias, scripts de instalación y workflows de CI/CD (`pull_request_target`, `workflow_run`, pines SHA, permisos).
2. **Orquestación y cobertura (`Sentinel Audit`):** Ejecución de analizadores con registro explícito de qué se analizó y qué quedó fuera de alcance; ninguna señal se reporta como limpia si el verificador no se ejecutó.
3. **Verificación en entorno controlado (`NOARTEX` + `Sentinel Runtime`):** Cuando se requiere reproducir comportamiento en tiempo de ejecución, las pruebas se ejecutan bajo límites de capacidad (`R0–R3`) y observación de procesos/red mediante eBPF.
4. **Atestación y trazabilidad (`Sigweld` + `Sentinel Oracle`):** Los reportes, manifiestos y artefactos resultantes pueden sellarse con firma híbrida post-cuántica (`Ed25519 + ML-DSA-65/87`) y verificación de integridad para evitar alteraciones posteriores.

**Alcance y límites**

- Análisis estático y de cadena de suministro; la ejecución dinámica solo ocurre en un entorno aislado y con autorización del propietario.
- Los hallazgos se entregan con cobertura explícita y adjudicación humana. Nada se publica ni se envía a terceros sin aprobación.
- No se accede a repositorios privados, credenciales ni infraestructura de terceros sin autorización.

Para coordinar alcance y disponibilidad: `nighttracesec@gmail.com` o `sleytherjavier2025@gmail.com`.

---

## Contribuciones Aceptadas en Proyectos Externos

Pull requests abiertos desde `@javier20dev25` y **fusionados** en repositorios de terceros (excluyendo repositorios propios), ordenados por fecha de merge:

- **`securego/gosec` #1839** — Evita el checkout de forks en el job privilegiado de revisión con IA. ([commit](https://github.com/securego/gosec/commit/bf79d426d80c123c863146937d400413bd37cc33))
- **`nasa/spacewasm` #220** — Sanitiza contenido suministrado por artefactos en el workflow de comentarios. ([commit](https://github.com/nasa/spacewasm/commit/190e1673373c90487a776f29cb1a4dc1bb43f43c))
- **`bordoni/fakerpress` #250** — Usa `oven-sh/setup-bun` en el workflow de ZIP. ([merge commit](https://github.com/bordoni/fakerpress/commit/2f05604d0c4d495fdec9325538aabfece5fcfe94))
- **`punkpeye/fastmcp` #303** — Hardening de CI/CD (1 problema de seguridad, 6 buenas prácticas). ([commit](https://github.com/punkpeye/fastmcp/commit/973192a841b717a1383d1a79ad5c2cf1d48b8d9a))
- **`deepzz0/awesome-fido2` #1** — Inclusión de Sentinel Oracle en el catálogo oficial de la comunidad FIDO2. ([merge commit](https://github.com/deepzz0/awesome-fido2/commit/6cfa3aed37db16846413233a000f99f8413dbda4))

*(Nota: por la suspensión de `@javier20dev25`, GitHub oculta las páginas de esos PRs; por eso cada entrada enlaza al commit de merge/aterrizaje, que permanece público.)*

---

## Pull Requests Abiertos en Proyectos Externos

PRs enviados desde `@javier20dev25` que siguen abiertos (no fusionados al 2026-12-04):

- **`fastify/fastify` #7141** — `ci: replace unverified remote curl install with corepack enable in package-manager-ci`. ([PR](https://github.com/fastify/fastify/pull/7141))
- **`googleapis/js-genai` #2091** — `fix(build): remove automatic prepare lifecycle script to harden supply chain install`. ([PR](https://github.com/googleapis/js-genai/pull/2091))
- **`modelcontextprotocol/typescript-sdk` #2603** — `Sentinel: harden CI/CD (29 best practices)`. ([PR](https://github.com/modelcontextprotocol/typescript-sdk/pull/2603))

*(Nota: las páginas de estos PRs también pueden no resolver mientras la cuenta esté suspendida.)*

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

---

## Pull Requests abiertas (en revision)

- **AdaptiveCpp/AdaptiveCpp #2366** - CI/CD hardening of the self-hosted benchmark workflow: least privilege instead of write-all, remove the contributor-triggerable 'edited' event, and set persist-credentials: false. ([PR #2366](https://github.com/AdaptiveCpp/AdaptiveCpp/pull/2366))

## Liderazgo y perfil profesional

Soy **Sleyther Javier Pérez Delgado**, fundador y CEO de **NIGHTTRACE Security Intelligence**. Mi trayectoria profesional incluye operaciones y cumplimiento aduanero, formación en inteligencia de negocios y análisis de datos, y desarrollo independiente de herramientas defensivas de código abierto para seguridad de software, cadena de suministro, telemetría y gobernanza de agentes.

El CV en inglés reúne mi experiencia, formación, contribuciones y proyectos del ecosistema. Está disponible para consulta y descarga:

- [Download CV (PDF)](CV_Sleyther_Javier_Perez_Delgado.pdf)
- [Editable CV (DOCX)](CV_Sleyther_Javier_Perez_Delgado.docx)
- [CV source (Markdown)](CV_Sleyther_Javier_Perez_Delgado.md)
- [CV source (plain text)](CV_Sleyther_Javier_Perez_Delgado.txt)

Contacto: [sleytherjavier2025@gmail.com](mailto:sleytherjavier2025@gmail.com) | [nighttracesec@gmail.com](mailto:nighttracesec@gmail.com)
