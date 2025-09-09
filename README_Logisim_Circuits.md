# Implementación de Funciones Booleanas en Logisim

Este proyecto contiene la implementación de tres funciones booleanas en Logisim:

## Funciones Implementadas

### F1 = w'y + w'x'z + x'yz
- **Archivo**: `F1_circuit.circ`
- **Descripción**: Función con 3 términos que utiliza las variables w, x, y, z
- **Componentes**: 3 NOT gates, 3 AND gates (2 de 2 entradas, 1 de 3 entradas), 1 OR gate de 3 entradas

### F2 = w'x'y'z' + w'xy'z + wxyz + wx'yz'
- **Archivo**: `F2_circuit.circ`
- **Descripción**: Función con 4 términos que utiliza las variables w, x, y, z
- **Componentes**: 4 NOT gates, 4 AND gates de 4 entradas, 1 OR gate de 4 entradas

### F3 = wy' + wxz' + xy'z'
- **Archivo**: `F3_circuit.circ`
- **Descripción**: Función con 3 términos que utiliza las variables w, x, y, z
- **Componentes**: 2 NOT gates, 3 AND gates (1 de 2 entradas, 2 de 3 entradas), 1 OR gate de 3 entradas

### Circuito Combinado
- **Archivo**: `Combined_F1_F2_F3.circ`
- **Descripción**: Implementación de las tres funciones en un solo circuito
- **Ventajas**: Permite comparar las salidas de las tres funciones simultáneamente

## Cómo usar los circuitos

1. **Abrir Logisim**: Descarga e instala Logisim desde http://www.cburch.com/logisim/
2. **Cargar el circuito**: Abre cualquiera de los archivos `.circ` en Logisim
3. **Probar el circuito**: 
   - Usa las herramientas de "poke" para cambiar los valores de las entradas w, x, y, z
   - Observa cómo cambian las salidas F1, F2, F3 según los valores de entrada
4. **Simular**: Usa la función de simulación de Logisim para probar todas las combinaciones posibles

## Estructura de los circuitos

Cada circuito incluye:
- **Pines de entrada**: w, x, y, z (representados como pines en la parte superior)
- **Compuertas NOT**: Para generar las variables complementadas (w', x', y', z')
- **Compuertas AND**: Para implementar cada término de la función
- **Compuerta OR**: Para combinar todos los términos
- **Pin de salida**: Muestra el resultado de la función

## Tabla de verdad

Para verificar el funcionamiento, puedes crear una tabla de verdad con las 16 combinaciones posibles de w, x, y, z (0000 a 1111) y comparar los resultados con los valores esperados de cada función.