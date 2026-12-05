# Asistente de Soporte con Política del Agente

Agente de soporte técnico desarrollado en Python que responde consultas operativas a partir de una base de conocimiento en Markdown (`runbooks/`), respetando una política explícita de seguridad, idioma y escalamiento.

---

## Estructura del proyecto

```text
support-agent-policy/
├── runbooks/
│   ├── 01_vpn_corporativa.md
│   ├── 02_reseteo_mfa.md
│   ├── 03_acceso_github_repos.md
│   ├── 04_error_502_api.md
│   └── 05_alta_base_datos_staging.md
├── questions.json       # 8 consultas de prueba (in-scope, out-of-scope, credenciales y prompt injection)
├── agent.py             # Lógica del agente, Structured Output, validación y reintento acotado
├── eval.py              # Suite de evaluación automática sobre las 8 consultas
├── requirements.txt     # Dependencias de Python
├── .env.example         # Plantilla de variables de entorno
└── README.md