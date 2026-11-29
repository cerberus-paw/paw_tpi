# paw_tpi

Repositorio para el TP Integrador de Programación en Ambientes Web (UNLu).

Aplicación: **IndieCinema**, una plataforma web para organizar proyecciones de cine amateur e
independiente.

## Entregas

| Entrega | Contenido | Fecha |
| --- | --- | --- |
| [Entrega 1](entrega-1/) | Propuesta general de la aplicación (presupuesto funcional y temporal) y sitemap | 31/08 |
| [Entrega 2](entrega-2/) | Wireframes y definición de la arquitectura y el modelo de objetos | 14/09 |
| [Entrega 3](entrega-3/) | Primer flujo completo desplegado: registro e ingreso con roles, funciones y cartelera, y seguridad aplicada | 19/10 |
| [Entrega 4](entrega-4/) | La reserva de una función (lugares libres, «Mis reservas» y los paneles del organizador y del administrador), la votación de títulos y el acuerdo de fecha, y los [entornos de desarrollo y producción](entrega-4/entornos.md) | 09/11 |
| [Entrega final](entrega-final/) | IndieCinema 1.0.0: los cinco subsistemas de la propuesta, con moderación y recaudación nuevos, desplegados en https://indiecinema.duckdns.org | 23/11 |

## Uso de inteligencia artificial

Claude Code (Anthropic) se usó para:

- escribir y corregir código del back y del front (controladores, servicios, migraciones, plantillas Twig, CSS y JavaScript) en los cinco subsistemas;
- las pruebas de PHPUnit y Playwright, la CI/CD y el despliegue en AWS;
- la documentación.

Cada cambio salió de una tarea de Jira, fue en su propio PR con la CI en verde y se probó a mano antes de darlo por terminado. Las decisiones de diseño, el modelo de datos y las reglas del negocio son del grupo.

## Integrantes — Grupo Cerberus

- Salvador Baez
- Mateo Nomico
- Tomás Resnik
- Agustina Ortiz
