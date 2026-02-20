# Практична робота 12.1: Multi-protocol Gateway на базі OpenHAB

# Опис проекту
Цей проект демонструє створення інтелектуального шлюзу для об'єднання протоколів CoAP (вхідні дані) та HTTP (вихідні дані). OpenHAB виступає в ролі центрального хаба, який нормалізує дані та забезпечує їхню інтероперабельність.

# Protocol Transformation Flow Diagram

```mermaid
graph LR
    A[CoAP Simulation Device] -->|GET request| B(OpenHAB Core)
    B -->|Rules Transformation| C{JSON Formatter}
    C -->|POST JSON| D[External HTTP API]
    B --- E[Sitemap UI]
