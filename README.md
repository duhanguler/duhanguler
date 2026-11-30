# Duhan Güler

Backend and systems engineer building Kafka/PostgreSQL tooling, developer observability, and applied AI pipelines in Java, Python, Go, and TypeScript.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-duhanguler-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/duhanguler)
[![PyPI - flask-deck](https://img.shields.io/pypi/v/flask-deck?style=flat-square&label=flask-deck&color=18181b&logo=pypi&logoColor=white)](https://pypi.org/project/flask-deck/)
[![PyPI - flask-lens](https://img.shields.io/pypi/v/flask-lens?style=flat-square&label=flask-lens&color=18181b&logo=pypi&logoColor=white)](https://pypi.org/project/flask-lens/)
[![PyPI - omrkit](https://img.shields.io/pypi/v/omrkit?style=flat-square&label=omrkit&color=18181b&logo=pypi&logoColor=white)](https://pypi.org/project/omrkit/)
[![Homebrew Tap](https://img.shields.io/badge/Homebrew-duhanguler%2Ftap-18181b?style=flat-square&logo=homebrew&logoColor=white)](https://github.com/duhanguler/homebrew-tap)

## Open-Source Projects

| Project | Stack | Summary | Try It |
| :--- | :--- | :--- | :--- |
| [spring-dlt-deck](https://github.com/duhanguler/spring-dlt-deck) | Java 25, Spring Boot 4.2, Kafka 4, PostgreSQL | Kafka dead-letter topic triage, schema-aware poison-pill inspection, PII redaction, and key-ordered canary replay (starter or standalone container). | `docker compose up` |
| [pgveil](https://github.com/duhanguler/pgveil) | Go, PostgreSQL Wire v3, `libpg_query` 17, MCP | PostgreSQL wire proxy and MCP server with AST SQL firewall, virtual row-level security, dynamic PII masking, and HITL holds. | `brew install duhanguler/tap/pgveil && pgveil demo` |
| [flask-deck](https://github.com/duhanguler/flask-deck) | Python, Flask, SQLAlchemy 2.0, WSGI | Admin panel and operations console for Flask with relational search, IAM/TOTP/Passkeys/OIDC, approvals, hash-chained audit logs, REST API, and MCP. | [Live Demo](https://flask-deck.vercel.app/admin/) · `uvx flask-deck demo` |
| [omr](https://github.com/duhanguler/omr) | Python, OpenCV, FastAPI, React | Optical Mark Recognition engine with ArUco/QR PDF sheet generation, smudge-filtered bubble scanning, CTT psychometrics, and 6-language web studio. | [Live Studio](https://omrkit-studio.onrender.com/) · `pip install omrkit` |
| [flask-lens](https://github.com/duhanguler/flask-lens) | Python, Flask, SQLAlchemy, `cProfile` | Request profiler, SQL/N+1 inspector, `EXPLAIN` analyzer, SVG flamegraph, request replayer, and pytest query-count guardrails for Flask. | `pip install flask-lens` |
| [datadeck](https://github.com/duhanguler/datadeck) | PHP 8.1+, TypeScript, React, WordPress | GPLv2+ admin columns, inline spreadsheet editor, AST bulk formulas, and change rollback for WordPress and WooCommerce. | [WP Playground](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/duhanguler/datadeck/main/.wordpress-org/blueprints/blueprint.json) |

## Selected Private / Commercial Systems (NDA)

| System | Stack | Summary |
| :--- | :--- | :--- |
| AI Media Post-Production Platform | Python, FastAPI, PyTorch, WhisperX, FFmpeg, React, Redis, PostgreSQL | Automated speech enhancement, silence cutting, Premiere Pro/DaVinci Resolve XMEML timeline exports, cached 18 TB NAS gateway, and distributed GPU workers. |
| Multi-Tenant Video Dubbing & Clipping SaaS | Python, Flask, PostgreSQL, Vue 3, RunPod GPU, Demucs, WhisperX, ONNX | 11-language synchronized video dubbing and clipping (<20s GPU analysis per 10-min video), speaker voiceprint matching, SSE job tracking, and 6-tier RBAC. |
| IT Asset Management & Endpoint Agent | Go, PostgreSQL, REST, SHA-256, S.M.A.R.T. | Cross-platform single-binary agent (<20 MB RAM) for Windows, Linux, and macOS with hardware fingerprinting, SCD Type 2 custody history, and signed self-updates. |
| Database Backup & Ransomware Protection | Windows VSS, SQL, AES-256, S3/R2/B2, SFTP/SMB | Live volume/database snapshotting (MSSQL, MySQL, PostgreSQL), decoy-file ransomware halt detection, encrypted 3-2-1 replication, and automated restore checks. |
| National Association ERP & Job Marketplace | Python, Flask, SQLAlchemy, Alembic, MariaDB, Fernet, WeasyPrint | 47-table membership ERP with application-layer PII encryption, HMAC payment callbacks, PDF dossier generation, and a two-sided hiring board. |
| Customs & Bonded Warehouse WMS | Web WMS, Barcode/QR, Android Handhelds, ERP | 3D rack/bin addressing across bonded and free-storage zones, gate/weighbridge kiosk integration, statutory customs ledgers, and e-invoice billing. |

## Core Stack

- **Backend:** Java (Spring Boot, Spring Kafka), Python (FastAPI, Flask, Django, SQLAlchemy), Go, TypeScript
- **Data & Messaging:** PostgreSQL (Wire v3, PG17 AST, JSONB), MariaDB/MySQL, SQLite, Apache Kafka, Redis, S3/R2
- **Security & Auth:** OAuth 2.0 / OIDC (PKCE), JWT/JWKS, WebAuthn Passkeys, TOTP, CSP, SQL AST firewalls
- **Frontend & Infra:** React, Vue 3, Tailwind CSS, Docker, Kubernetes/Helm, OpenTelemetry, Prometheus, GitHub Actions
