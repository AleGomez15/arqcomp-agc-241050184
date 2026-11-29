# Proyecto 1 - ALU

**Nombre:** Alejandra Gómez
**Matrícula:** 241050184
**Equipo:** DRESS TO IMPRESS
**Materia:** Arquitectura de Computadoras

## Diseño de la ALU

La ALU es la Unidad Aritmético Lógica del AGC. Recibe dos datos de entrada A y B, un selector de operación, y entrega un resultado con banderas.

**Entradas:**
- A (8 bits)
- B (8 bits)
- Sel (3 bits) - selecciona qué operación hacer

**Salidas:**
- Resultado (8 bits)
- Zero - se activa si el resultado es 0
- Carry - se activa si hay acarreo en suma/resta

**Simulación:** Wokwi con ESP32

## Tabla de operaciones

| Sel | Operación | Qué hace | Ejemplo |
| --- | --- | --- | --- |
| 000 | ADD | Suma A + B | 5 + 3 = 8 |
| 001 | SUB | Resta A - B | 5 - 3 = 2 |
| 010 | AND | AND bit a bit | 5 AND 3 = 1 |
| 011 | OR | OR bit a bit | 5 OR 3 = 7 |
| 100 | XOR | XOR bit a bit | 5 XOR 3 = 6 |
| 101 | NOT | Invierte A | NOT 5 = 250 |
| 110 | SHL | Desplaza A a la izquierda | 5 << 1 = 10 |
| 111 | SHR | Desplaza A a la derecha | 5 >> 1 = 2 |

## Funciona

La ALU recibe A y B, según el selector hace la operación y muestra el resultado y las banderas Zero y Carry.

## Midió

Se probaron todas las operaciones de la tabla con diferentes valores de A y B y se verificó que el resultado y las banderas fueran correctos en la simulación.

## Argumentó

La ALU es necesaria porque el AGC necesita hacer cuentas para navegación, comparar valores y tomar decisiones. Sin ALU no podría sumar posiciones ni comparar datos.

## Declaración de uso de IA

Se utilizó IA como apoyo para organizar la documentación y revisar redacción. El diseño, tabla de operaciones y validación son de autoría propia.
