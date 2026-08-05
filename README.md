# market-intel-agents

Pipeline de subagentes de Claude Code para investigar el mercado de una productora de contenido en lanzamiento (fundador: Pablo Volpini, CABA, Argentina, operacion 100% remota en Argentina, Uruguay y Chile) y producir un informe de mercado cerrado y accionable.

El negocio tiene dos fases.

Fase 1 (ahora): contenido para redes (reels), guion/speech, edicion de video y diseno de portadas, para PyMEs sin equipo propio de contenido.

Fase 2 (escala): pre/produccion/post-produccion de podcast y streaming en vivo para empresas grandes, con foco institucional. Caso de referencia propio: Biosalud 360.

El negocio todavia no tiene nombre comercial. Ningun agente debe inventar uno.

## Que hace

Cuatro subagentes nativos de Claude Code, orquestados en orden fijo.

Supervisor: orquesta y audita cada entrega, no investiga ni redacta.

Researcher: investiga mercado, competidores y precios de referencia en Argentina, Uruguay y Chile, con fuentes.

Analyst: procesa lo investigado. segmentos, pricing sugerido, competidores mapeados, 2 o 3 diferenciales de marca propuestos y riesgos.

Reporter: redacta el informe final ejecutivo.

Cada entrega pasa por un checklist de auditoria del Supervisor (fuentes verificables, fase de negocio correcta, completitud, sin contradicciones) antes de habilitar la siguiente etapa, con maximo 2 reintentos por agente. Todo queda registrado en logs/supervisor-audit.log.

## Como correrlo

Este proyecto esta pensado para correr dentro de Claude Code. Los subagentes en .claude/agents/ son nativos de Claude Code, no un script standalone.

Paso 1: abri este repo en Claude Code.

Paso 2: revisa o edita config/market.config.yaml si queres ajustar algun dato de contexto.

Paso 3: pedile a Claude Code que use el subagente supervisor para correr el pipeline completo. Por ejemplo: Usa el subagente supervisor para correr el pipeline completo de investigacion de mercado, researcher, analyst, reporter, auditando cada entrega antes de avanzar.

Ver CLAUDE.md para el detalle del flujo y scripts/run-pipeline.sh para un prompt de referencia.

## Orden de ejecucion

Supervisor, luego Researcher con auditoria, luego Analyst con auditoria, luego Reporter con auditoria final y firma.

## Donde queda cada cosa

outputs/raw contiene los hallazgos crudos del Researcher, por pais.
outputs/processed contiene el analisis estructurado del Analyst.
outputs/reports contiene el informe final, informe-mercado-fecha.md.
logs/supervisor-audit.log contiene el registro de auditorias del Supervisor.

## Estado inicial

Este commit contiene la estructura y los subagentes ya definidos, con config/market.config.yaml cargado con el contexto de negocio provisto por el fundador. No contiene datos de mercado todavia, esos los genera el Researcher la primera vez que se corre el pipeline.
