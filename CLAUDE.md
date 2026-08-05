# CLAUDE.md — market-intel-agents

Instrucciones de proyecto para Claude Code al trabajar en esta carpeta.

## Qué es esto

Un pipeline de subagentes que investiga el mercado de una productora de
contenido en lanzamiento (fundador: Pablo Volpini — CABA, Argentina,
operación 100% remota en Argentina, Uruguay y Chile) y entrega un informe de
mercado cerrado y accionable.

El negocio todavía no tiene nombre comercial. Ningún agente debe
inventar uno ni asumir uno en ningún entregable.

Contexto completo del negocio (fases, servicios, geografías, caso de
referencia Biosalud 360) en config/market.config.yaml. Todos los
subagentes deben leer ese archivo antes de trabajar.

## Flujo del pipeline

Supervisor
   |
      |--> Researcher   -> escribe en outputs/raw/
         |      |
            |   auditoria Supervisor --(falla, max 2 reintentos)--> Researcher corrige
               |      | (OK)
                  |      v
                     |--> Analyst       -> lee outputs/raw/, escribe en outputs/processed/
                        |      |
                           |   auditoria Supervisor --(falla, max 2 reintentos)--> Analyst corrige
                              |      | (OK)
                                 |      v
                                    |--> Reporter      -> lee outputs/processed/ y outputs/raw/,
                                              |             escribe en outputs/reports/informe-mercado-[fecha].md
                                                        v
                                                           auditoria final + firma del Supervisor, agregada al final del informe

                                                           El Supervisor (.claude/agents/supervisor.md) es el único que orquesta
                                                           el orden y decide cuándo habilitar al siguiente agente. No investiga ni
                                                           redacta contenido de mercado.

                                                           Cada validación (pase o falla) queda registrada en
                                                           logs/supervisor-audit.log.

                                                           ## Cómo invocarlo

                                                           Opción A — pipeline completo en Claude Code, invocando al Supervisor:

                                                           /agents

                                                           y luego pedile explícitamente:

                                                           Ejecutá el pipeline completo de market intelligence: Researcher, Analyst, Reporter,
                                                           auditando cada entrega antes de avanzar, según tu rol de supervisor.

                                                           O, más simple, en el chat de Claude Code:

                                                           Usá el subagente supervisor para correr el pipeline completo de investigación de mercado.

                                                           Opción B — script disparador (ver scripts/run-pipeline.sh): imprime el
                                                           prompt exacto para pegar en Claude Code y dispara el orden correcto. No
                                                           reemplaza a Claude Code — es una ayuda de invocación, ya que los subagentes
                                                           nativos se ejecutan dentro de una sesión de Claude Code, no por CLI directa.

                                                           ## Reglas generales para todos los agentes

                                                           - No inventar nombre comercial para el negocio.
                                                           - No inventar datos de mercado. Todo dato lleva fuente o está marcado
                                                             explícitamente como estimación.
                                                             - Distinguir siempre Fase 1 (PyMEs, contenido para redes) de Fase 2
                                                               (empresas grandes, podcast/streaming corporativo).
                                                               - Cubrir siempre las 3 geografías: Argentina, Uruguay, Chile.
                                                               - Los diferenciales de marca son un entregable explícito del Analyst
                                                                 (2-3 propuestas concretas), no un pendiente abierto.

                                                                 ## Estructura de carpetas

                                                                 market-intel-agents/
                                                                 - README.md
                                                                 - CLAUDE.md
                                                                 - config/market.config.yaml
                                                                 - .claude/agents/supervisor.md
                                                                 - .claude/agents/researcher.md
                                                                 - .claude/agents/analyst.md
                                                                 - .claude/agents/reporter.md
                                                                 - scripts/run-pipeline.sh
                                                                 - outputs/raw/
                                                                 - outputs/processed/
                                                                 - outputs/reports/
                                                                 - logs/supervisor-audit.log
                                                                 
