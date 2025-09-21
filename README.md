# SIGET – Simulación de Algoritmos de Planificación

Este repositorio contiene la implementación y simulación de algoritmos de planificación de procesos aplicados al Sistema de Gestión de Emergencias y Tareas (SIGET).

## Objetivos
- Implementar algoritmos de planificación que mejoren la atención hospitalaria.
- Analizar el desempeño de Round Robin (Quantum = 3) y Prioridad en escenarios simulados.
- Comparar tiempos de respuesta, equidad y eficiencia en la asignación de recursos.

## Algoritmos Implementados
- Round Robin (Quantum = 3): distribuye el tiempo de CPU de manera equitativa entre los procesos.
- Prioridad: atiende primero las emergencias, aunque puede generar inanición en procesos rutinarios.


## Ejecución
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/usuario/siget.git
   cd siget
## Ejecutar la simulación:
python siget_scheduler.py --alg rr --quantum 2
python siget_scheduler.py --alg priority
