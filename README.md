# Agentic Geospatial & Regulatory Governance Harness

Arquitetura de **orquestracao de agentes de IA, catalogo de skills reutilizaveis, integracao MCP/GIS e governanca em tempo de execucao** para setores regulados (Agronegocio, Florestal, Energia, Saneamento e Geoespacial).

## Pilares Implementados
* **Agent Harness & Catalogo de Skills (`agent_harness_orchestrator.py`):** Orquestra agentes conectados a ferramentas MCP e camadas geoespaciais (Esri/ArcGIS, CAR/IBAMA, SCADA/GIS).
* **Governanca Runtime (NIST AI RMF, ISO/IEC 42001 & OWASP LLM):** Aplica principio do privilegio minimo por perfil, teto de extracao de dados e bloqueio de Prompt Injection antes da execucao.
* **Telemetria & Evidencias de Homologacao (`telemetry_and_homologation.sql`):** Persiste metricas de latencia, bloqueios e criterios de aceite em SQLite/SQL para auditoria operacional.
* **Painel Executivo (`painel_governanca_agentica.html`) & CI/CD (`.github/workflows/ci.yml`):** Validacao automatizada via GitHub Actions.
