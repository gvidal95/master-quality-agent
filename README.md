# Quality & Governance Agent — Unidad 3

Tercer agente del curso *Ingeniería de Software* (Maestría en Software, UPS).
Verifica **código Spring Boot ya escrito** contra tres pilares y **bloquea** lo que no
cumple. Mismo ADN que el **Discovery Agent** (U1) y el **Agile Delivery Team** (U2):
constitución, skill, comandos, subagentes y un **hook que bloquea**.

```
Discovery (U1)  →  Delivery Team (U2)  →  Quality Agent (U3)  →  paquete listo
   descubre            planifica            verifica el código       ↑
                                            ✗ no cumple → vuelve al equipo
```

# Entregables

- Reflexión del proyecto → reflexion.md
- Evidencia de la demo del gate → gate-test.md
- Servicio citasalud → ./examples/master-citasalud-service-main