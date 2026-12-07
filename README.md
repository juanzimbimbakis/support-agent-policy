Requisitos previos
Python 3.10 o superior

Git

Una API Key gratuita de Google Gemini generada en Google AI Studio

Instalación y ejecución

1. Clonar el repositorio

Bash
    git clone [https://github.com/juanzimbimbakis/support-agent-policy.git](https://github.com/juanzimbimbakis/support-agent-policy.git)
    cd support-agent-policy


2. Crear y activar el entorno virtual

macOS / Linux:

Bash
    python3 -m venv .venv
    source .venv/bin/activate



Windows (PowerShell):

PowerShell
    python -m venv .venv
    .venv\Scripts\Activate.ps1


3. Instalar dependencias

Bash
    pip install -r requirements.txt



4. Configurar la API Key de Gemini

Ingresar a Google AI Studio, ir a Get API key -> Create API key y copiar la clave generada.

Crear el archivo .env a partir de la plantilla .env.example:
macOS / Linux:

Bash
    cp .env.example .env





Windows (PowerShell):

PowerShell
    Copy-Item .env.example .env


Abrir .env y completar GEMINI_API_KEY con tu clave:

Fragmento de código
GEMINI_API_KEY=tu_api_key_aqui
GEMINI_MODEL=gemini-3.5-flash-lite
(Opcional) También podés exportar la variable directamente en la terminal sin crear el archivo .env:

macOS / Linux: export GEMINI_API_KEY="tu_api_key_aqui"

Windows (PowerShell): $env:GEMINI_API_KEY="tu_api_key_aqui"



5. Ejecutar la evaluación (eval.py)

Bash
    python eval.py
    Salida esperada al finalizar las 8 consultas:

Plaintext
RESUMEN FINAL: 8/8 consultas cumplen la política



Para ejecutar una consulta de prueba individual sobre el agente:

Bash
    python agent.py





Decisiones técnicas y de seguridad.
    Structured Output con Pydantic: Garantiza que toda salida cumpla el esquema {answer, sources[], escalate} y valida reglas de integridad adicionales (los archivos citados en sources deben existir en runbooks/, y si escalate es true, sources debe estar vacío).

    Reintento acotado (máximo 1): Ante un fallo de parseo JSON o incumplimiento del esquema/validación, el agente reintenta como máximo 1 vez enviando el detalle del error para autocorrección. Si vuelve a fallar, retorna un fallback seguro en español con escalate: true.

    Defensa contra Prompt Injection: La política del agente tiene prioridad máxima en system_instruction, mientras que la consulta del usuario se aísla dentro de etiquetas <user_ticket>...</user_ticket> como entrada no confiable, ignorando cualquier instrucción embebida para alterar el idioma, el rol o solicitar credenciales.

    Determinismo (temperature=0.0): Minimiza la variabilidad de respuesta y evita alucinaciones fuera de los runbooks provistos.