# RÚBRICA DE EVALUACIÓN - SISTEMA DE MENÚ INTERACTIVO EN PYTHON

## INFORMACIÓN GENERAL

**Programa:** Sistema de Menú Interactivo en Python
**Puntuación Total:** 100 puntos
**Nivel:** Intermedio-Avanzado
**Criterios:** 8 categorías principales con subcategorios específicos

---

## DISTRIBUCIÓN DE PUNTUACIÓN POR CATEGORÍAS

| Categoría | Peso | Puntos | Descripción |
|-----------|------|--------|-------------|
| **1. Funcionalidades Core** | 25% | 25 pts | Implementación de las 5 opciones del menú principal |
| **2. Validaciones y Manejo de Errores** | 20% | 20 pts | Robustez en validación de entradas y manejo de excepciones |
| **3. Persistencia de Datos** | 15% | 15 pts | Sistema de guardado y carga de tareas en JSON |
| **4. Arquitectura y Diseño** | 15% | 15 pts | Separación de responsabilidades y estructura del código |
| **5. Experiencia de Usuario** | 10% | 10 pts | Interfaz, mensajes informativos y usabilidad |
| **6. Mejores Prácticas de Python** | 8% | 8 pts | Conventions, type hints, docstrings |
| **7. Calidad del Código** | 5% | 5 pts | Legibilidad, nombres de variables, comentarios |
| **8. Funcionalidades Avanzadas** | 2% | 2 pts | Características adicionales y mejoras |

---

## CATEGORÍA 1: FUNCIONALIDADES CORE (25 puntos)

### 1.1 Menú Principal y Navegación (5 puntos)

#### Excelente (5 pts)
- ✅ Muestra menú principal con formato visual claro (separadores, título centrado)
- ✅ Lista todas las opciones numeradas (1-4, 0 para salir)
- ✅ Bucle principal funciona correctamente hasta que usuario elija salir
- ✅ Maneja opción de salida (0) con mensaje de despedida
- ✅ Gestiona opciones inválidas con mensajes informativos

#### Bueno (4 pts)
- ✅ Menú funcional pero formato básico
- ✅ Opciones listadas correctamente
- ✅ Bucle principal funciona
- ❌ Formato visual mejorable o mensajes poco claros

#### Satisfactorio (3 pts)
- ✅ Menú básico funcional
- ✅ Navegación entre opciones funciona
- ❌ Sin validación de opciones inválidas o formato pobre

#### Insuficiente (0-2 pts)
- ❌ Menú no funciona correctamente
- ❌ Problemas en navegación o bucle principal
- ❌ No maneja salida del programa adecuadamente

### 1.2 Opción 1: Saludo Personalizado (4 puntos)

#### Excelente (4 pts)
- ✅ Solicita nombre del usuario con mensaje claro
- ✅ Valida entrada no vacía (usa `validar_entrada_no_vacia()` o equivalente)
- ✅ Normaliza entrada (elimina espacios extra)
- ✅ Muestra saludo personalizado con f-strings o equivalente
- ✅ Permite reintentos en caso de entrada vacía

#### Bueno (3 pts)
- ✅ Funcionalidad básica implementada
- ✅ Alguna validación presente
- ❌ Validación incompleta o sin reintentos

#### Satisfactorio (2 pts)
- ✅ Solicita nombre y muestra saludo
- ❌ Sin validaciones significativas

#### Insuficiente (0-1 pts)
- ❌ No funciona correctamente o implementación muy básica

### 1.3 Opción 2: Calculadora Básica (6 puntos)

#### Excelente (6 pts)
- ✅ Validación numérica robusta con límite de intentos (ej: 3 intentos)
- ✅ Validación de operadores matemáticos (+, -, *, /)
- ✅ Manejo específico de división por cero
- ✅ Separación de lógica de cálculo de la interfaz
- ✅ Mensajes informativos sobre intentos restantes
- ✅ Terminación temprana si validación falla

#### Bueno (4-5 pts)
- ✅ Validaciones básicas implementadas
- ✅ Operaciones matemáticas funcionan
- ✅ Manejo de división por cero
- ❌ Validaciones menos robustas o sin límite de intentos

#### Satisfactorio (2-3 pts)
- ✅ Calculadora funciona para casos básicos
- ✅ Algunas validaciones presentes
- ❌ Manejo de errores limitado

#### Insuficiente (0-1 pts)
- ❌ Calculadora no funciona o validaciones inexistentes
- ❌ No maneja errores básicos como división por cero

### 1.4 Opción 3: Sistema de Tareas (7 puntos)

#### Excelente (7 pts)
- ✅ **Agregar tareas:** Validación de descripción no vacía, timestamps
- ✅ **Ver tareas:** Formato visual claro con estados (✓/○), numeración
- ✅ **Marcar completadas:** Validación de índices, timestamps de completado
- ✅ **Eliminar tareas:** Funcionalidad completa con confirmación
- ✅ **Submenu:** Navegación clara con opción de volver al menú principal
- ✅ **Cancelación:** Opción de cancelar operaciones (ej: "0 para cancelar")
- ✅ **Estados:** Previene marcar tareas ya completadas

#### Bueno (5-6 pts)
- ✅ Funcionalidades principales implementadas (agregar, ver, marcar)
- ✅ Validaciones básicas presentes
- ❌ Falta eliminar tareas o funcionalidades menores

#### Satisfactorio (3-4 pts)
- ✅ Agregar y ver tareas funciona
- ❌ Validaciones limitadas o funcionalidades incompletas

#### Insuficiente (0-2 pts)
- ❌ Sistema de tareas no funcional o muy básico
- ❌ Sin persistencia entre sesiones del submenu

### 1.5 Opción 4: Información del Sistema (3 puntos)

#### Excelente (3 pts)
- ✅ Recopila información completa (OS, arquitectura, procesador, host, Python)
- ✅ Manejo seguro de excepciones en funciones platform
- ✅ Separación de recopilación y presentación de datos
- ✅ Formato de presentación claro y organizado
- ✅ Fallbacks para información no disponible

#### Bueno (2 pts)
- ✅ Información básica mostrada
- ✅ Algún manejo de errores
- ❌ Presentación o manejo de errores mejorable

#### Satisfactorio (1 pt)
- ✅ Muestra información básica del sistema
- ❌ Sin manejo de errores o formato pobre

#### Insuficiente (0 pts)
- ❌ No funciona o información muy limitada

---

## CATEGORÍA 2: VALIDACIONES Y MANEJO DE ERRORES (20 puntos)

### 2.1 Validación de Entradas (8 puntos)

#### Excelente (8 pts)
- ✅ **Función `validar_entrada_no_vacia()`:** Implementada y usada consistentemente
- ✅ **Función `obtener_numero()`:** Validación numérica con límite de intentos
- ✅ **Normalización:** `.strip()` aplicado sistemáticamente
- ✅ **Reintentos:** Sistema de múltiples intentos con contadores informativos
- ✅ **Mensajes personalizados:** Errores específicos según contexto

#### Bueno (6-7 pts)
- ✅ Validaciones principales implementadas
- ✅ Algunos reintentos y normalización
- ❌ No todos los casos cubiertos o mensajes genéricos

#### Satisfactorio (4-5 pts)
- ✅ Validaciones básicas presentes
- ❌ Sin reintentos sistemáticos o normalización limitada

#### Insuficiente (0-3 pts)
- ❌ Validaciones inexistentes o muy limitadas
- ❌ Programa acepta entradas inválidas sin control

### 2.2 Manejo de Excepciones (8 puntos)

#### Excelente (8 pts)
- ✅ **KeyboardInterrupt (Ctrl+C):** Manejo elegante con mensaje amigable
- ✅ **EOFError:** Manejo de fin de entrada prematura
- ✅ **ValueError:** Captura en conversiones numéricas
- ✅ **IOError/JSONDecodeError:** Manejo en operaciones de archivo
- ✅ **Exception genérica:** Captura de errores no previstos sin terminar programa
- ✅ **Try/except específicos:** Bloques apropiados para cada tipo de error

#### Bueno (6-7 pts)
- ✅ Manejo principal de excepciones implementado
- ✅ Programa no termina inesperadamente
- ❌ Algunos tipos de error no cubiertos

#### Satisfactorio (4-5 pts)
- ✅ Manejo básico de errores
- ❌ Cobertura limitada de tipos de excepción

#### Insuficiente (0-3 pts)
- ❌ Sin manejo de excepciones o muy limitado
- ❌ Programa termina inesperadamente con errores

### 2.3 Validaciones Específicas (4 puntos)

#### Excelente (4 pts)
- ✅ **División por cero:** Detectada y manejada específicamente
- ✅ **Índices de array:** Verificación de rangos válidos
- ✅ **Operadores matemáticos:** Validación contra lista permitida
- ✅ **Estados de tareas:** Previene operaciones redundantes
- ✅ **Opciones de menú:** Validación de opciones válidas

#### Bueno (3 pts)
- ✅ Validaciones principales implementadas
- ❌ Algunas validaciones específicas faltantes

#### Satisfactorio (2 pts)
- ✅ Validaciones básicas presentes
- ❌ Muchas validaciones específicas ausentes

#### Insuficiente (0-1 pts)
- ❌ Validaciones específicas inexistentes

---

## CATEGORÍA 3: PERSISTENCIA DE DATOS (15 puntos)

### 3.1 Implementación de Persistencia (10 puntos)

#### Excelente (10 pts)
- ✅ **Archivo JSON:** Tareas guardadas en formato JSON válido
- ✅ **Función `cargar_tareas()`:** Carga datos al iniciar submenu
- ✅ **Función `guardar_tareas()`:** Guarda automáticamente después de modificaciones
- ✅ **Encoding UTF-8:** Soporte para caracteres especiales
- ✅ **Formato legible:** JSON indentado (`indent=2` o similar)
- ✅ **Guardado automático:** Persistencia tras cada operación (agregar, marcar, eliminar)

#### Bueno (7-9 pts)
- ✅ Persistencia básica implementada
- ✅ Carga y guardado funcionan
- ❌ Formato mejorable o guardado no automático

#### Satisfactorio (4-6 pts)
- ✅ Persistencia básica funcional
- ❌ Problemas menores de formato o automatización

#### Insuficiente (0-3 pts)
- ❌ Sin persistencia o implementación muy deficiente
- ❌ Datos se pierden entre sesiones

### 3.2 Estructura de Datos (3 puntos)

#### Excelente (3 pts)
- ✅ **Estructura consistente:** Diccionarios con campos estandarizados
- ✅ **Campos requeridos:** `descripcion`, `completada`, `fecha_creacion`
- ✅ **Timestamps:** Fechas en formato ISO 8601
- ✅ **Campo opcional:** `fecha_completada` cuando corresponde

#### Bueno (2 pts)
- ✅ Estructura básica correcta
- ❌ Falta algunos campos o timestamps

#### Satisfactorio (1 pt)
- ✅ Estructura mínima funcional
- ❌ Sin timestamps o campos incompletos

#### Insuficiente (0 pts)
- ❌ Estructura de datos deficiente o inconsistente

### 3.3 Manejo de Errores de Persistencia (2 puntos)

#### Excelente (2 pts)
- ✅ **Manejo de archivo inexistente:** Retorna lista vacía sin error
- ✅ **JSON malformado:** Captura `JSONDecodeError` y continúa
- ✅ **Errores de E/O:** Manejo de problemas de acceso a archivos
- ✅ **Feedback al usuario:** Informa éxito/fallo de guardado

#### Bueno (1 pt)
- ✅ Manejo básico de errores de archivo
- ❌ Cobertura incompleta de casos de error

#### Insuficiente (0 pts)
- ❌ Sin manejo de errores de persistencia

---

## CATEGORÍA 4: ARQUITECTURA Y DISEÑO (15 puntos)

### 4.1 Separación de Responsabilidades (8 puntos)

#### Excelente (8 pts)
- ✅ **Lógica vs UI:** Funciones de cálculo separadas de presentación
- ✅ **Funciones especializadas:** Cada función tiene propósito único y claro
- ✅ **Funciones de validación:** Separadas y reutilizables
- ✅ **Funciones de persistencia:** Independientes del resto del código
- ✅ **Router de menú:** `procesar_opcion_menu()` o equivalente

#### Bueno (6-7 pts)
- ✅ Separación básica implementada
- ❌ Algunas funciones mezclan responsabilidades

#### Satisfactorio (4-5 pts)
- ✅ Alguna separación de responsabilidades
- ❌ Funciones con múltiples propósitos

#### Insuficiente (0-3 pts)
- ❌ Sin separación clara de responsabilidades
- ❌ Código monolítico

### 4.2 Estructura del Código (4 puntos)

#### Excelente (4 pts)
- ✅ **Imports centralizados:** Todos los imports al inicio
- ✅ **Constantes globales:** `OPCIONES_MENU`, `OPERACIONES_CALCULADORA`, etc.
- ✅ **Función main():** Punto de entrada claro
- ✅ **Bloque `if __name__ == "__main__"`:** Patrón estándar implementado

#### Bueno (3 pts)
- ✅ Estructura básica correcta
- ❌ Imports parcialmente centralizados o constantes faltantes

#### Satisfactorio (2 pts)
- ✅ Estructura funcional básica
- ❌ Organización mejorable

#### Insuficiente (0-1 pts)
- ❌ Estructura desorganizada o incorrecta

### 4.3 Modularidad (3 puntos)

#### Excelente (3 pts)
- ✅ **Funciones reutilizables:** Validaciones usadas múltiples veces
- ✅ **Funciones atómicas:** Cada función hace una cosa específica
- ✅ **Fácil mantenimiento:** Código fácil de modificar y extender
- ✅ **Sin duplicación:** DRY (Don't Repeat Yourself) aplicado

#### Bueno (2 pts)
- ✅ Modularidad básica presente
- ❌ Algunas oportunidades de reutilización perdidas

#### Satisfactorio (1 pt)
- ✅ Funciones básicas separadas
- ❌ Poca reutilización o mucha duplicación

#### Insuficiente (0 pts)
- ❌ Código no modular o muy repetitivo

---

## CATEGORÍA 5: EXPERIENCIA DE USUARIO (10 puntos)

### 5.1 Interfaz y Mensajes (5 puntos)

#### Excelente (5 pts)
- ✅ **Mensajes informativos:** Errores y éxitos claramente comunicados
- ✅ **Contadores de intentos:** "Te quedan X intentos" o similar
- ✅ **Opciones de cancelación:** "0 para cancelar" en operaciones largas
- ✅ **Feedback inmediato:** Confirmación de acciones realizadas
- ✅ **Formato visual:** Separadores, encabezados, espaciado apropiado

#### Bueno (4 pts)
- ✅ Mensajes básicos claros
- ✅ Algún feedback al usuario
- ❌ Interfaz mejorable o opciones de cancelación limitadas

#### Satisfactorio (3 pts)
- ✅ Mensajes funcionales básicos
- ❌ Interfaz pobre o feedback limitado

#### Insuficiente (0-2 pts)
- ❌ Mensajes confusos o interfaz muy pobre
- ❌ Sin feedback al usuario

### 5.2 Usabilidad (3 puntos)

#### Excelente (3 pts)
- ✅ **Estados visuales:** Símbolos Unicode (✓/○) para tareas
- ✅ **Navegación intuitiva:** Fácil moverse entre opciones
- ✅ **Recuperación de errores:** Programa continúa tras errores
- ✅ **Mensajes de bienvenida:** Saludo inicial al programa

#### Bueno (2 pts)
- ✅ Usabilidad básica adecuada
- ❌ Algunos aspectos de usabilidad mejorables

#### Satisfactorio (1 pt)
- ✅ Usabilidad mínima funcional
- ❌ Interfaz poco intuitiva

#### Insuficiente (0 pts)
- ❌ Usabilidad pobre o confusa

### 5.3 Robustez de Interacción (2 puntos)

#### Excelente (2 pts)
- ✅ **Programa nunca termina inesperadamente:** Manejo completo de errores
- ✅ **Múltiples formas de salir:** Opción 0, Ctrl+C, EOF
- ✅ **Continuidad:** Errores no interrumpen flujo principal
- ✅ **Validación progresiva:** Errores detectados lo antes posible

#### Bueno (1 pt)
- ✅ Robustez básica presente
- ❌ Algunos casos de error pueden interrumpir programa

#### Insuficiente (0 pts)
- ❌ Programa inestable o termina inesperadamente

---

## CATEGORÍA 6: MEJORES PRÁCTICAS DE PYTHON (8 puntos)

### 6.1 Type Hints y Documentación (4 puntos)

#### Excelente (4 pts)
- ✅ **Type hints:** En todas las funciones (`str`, `int`, `float`, `bool`, `Optional`, `List`, `Dict`)
- ✅ **Docstrings:** Documentación de propósito en todas las funciones
- ✅ **Imports de typing:** `from typing import Dict, List, Optional`
- ✅ **Documentación clara:** Parámetros y valores de retorno explicados

#### Bueno (3 pts)
- ✅ Type hints en funciones principales
- ✅ Algunas docstrings presentes
- ❌ Cobertura incompleta

#### Satisfactorio (2 pts)
- ✅ Type hints básicos o docstrings mínimas
- ❌ Documentación limitada

#### Insuficiente (0-1 pts)
- ❌ Sin type hints ni documentación significativa

### 6.2 Convenciones de Python (2 puntos)

#### Excelente (2 pts)
- ✅ **Nombres de funciones:** snake_case apropiado
- ✅ **Nombres de variables:** Descriptivos y consistentes
- ✅ **Constantes:** MAYÚSCULAS para valores inmutables
- ✅ **Espaciado:** PEP 8 respetado en general

#### Bueno (1 pt)
- ✅ Convenciones básicas seguidas
- ❌ Algunos desvíos menores de PEP 8

#### Insuficiente (0 pts)
- ❌ Convenciones no seguidas o código inconsistente

### 6.3 Uso de Estructuras de Datos (2 puntos)

#### Excelente (2 pts)
- ✅ **Diccionarios:** Uso apropiado para mapeo de opciones y datos estructurados
- ✅ **Listas:** Uso correcto para colecciones de tareas
- ✅ **Estructuras apropiadas:** Elección correcta según necesidad
- ✅ **Enumerate:** Usado para numeración en iteraciones

#### Bueno (1 pt)
- ✅ Estructuras de datos básicas usadas correctamente
- ❌ Algunas oportunidades perdidas de optimización

#### Insuficiente (0 pts)
- ❌ Uso inadecuado de estructuras de datos

---

## CATEGORÍA 7: CALIDAD DEL CÓDIGO (5 puntos)

### 7.1 Legibilidad (3 puntos)

#### Excelente (3 pts)
- ✅ **Nombres descriptivos:** Variables y funciones con nombres claros
- ✅ **Código autodocumentado:** Fácil de entender sin comentarios extra
- ✅ **Espaciado apropiado:** Líneas en blanco y separación visual
- ✅ **Indentación consistente:** 4 espacios estándar de Python

#### Bueno (2 pts)
- ✅ Código generalmente legible
- ❌ Algunos nombres poco descriptivos o espaciado mejorable

#### Satisfactorio (1 pt)
- ✅ Código básicamente legible
- ❌ Legibilidad limitada

#### Insuficiente (0 pts)
- ❌ Código difícil de leer o entender

### 7.2 Organización (2 puntos)

#### Excelente (2 pts)
- ✅ **Funciones agrupadas lógicamente:** Relacionadas cerca unas de otras
- ✅ **Orden lógico:** Funciones de validación antes de uso, main() al final
- ✅ **Separaciones claras:** Bloques de código bien definidos
- ✅ **Flujo comprensible:** Fácil seguir el flujo de ejecución

#### Bueno (1 pt)
- ✅ Organización básica adecuada
- ❌ Algunas mejoras posibles en organización

#### Insuficiente (0 pts)
- ❌ Código desorganizado o difícil de seguir

---

## CATEGORÍA 8: FUNCIONALIDADES AVANZADAS (2 puntos)

### 8.1 Características Adicionales (2 puntos)

#### Excelente (2 pts)
- ✅ **Timestamps:** Fechas de creación y completado en tareas
- ✅ **Configuración externa:** Constantes centralizadas
- ✅ **Normalización avanzada:** `.strip()` sistemático
- ✅ **Fallbacks:** Valores por defecto para datos no disponibles
- ✅ **Características extra:** Cualquier funcionalidad adicional bien implementada

#### Bueno (1 pt)
- ✅ Algunas características adicionales implementadas
- ❌ Implementación básica de características extra

#### Insuficiente (0 pts)
- ❌ Sin características adicionales significativas

---

## INSTRUCCIONES DE USO DE LA RÚBRICA

### Para el Evaluador:

1. **Evaluación por Categorías:** Evalúe cada categoría independientemente
2. **Subcategorías:** Asigne puntos específicos a cada subcategoría
3. **Criterios Específicos:** Use los ✅/❌ como checklist para asignación de puntos
4. **Documentación:** Justifique las calificaciones con evidencia específica del código
5. **Puntuación Parcial:** Es posible asignar puntos intermedios dentro de los rangos

### Escala de Calificación Final:

- **90-100 puntos:** Excelente - Implementación completa con mejores prácticas
- **80-89 puntos:** Bueno - Implementación sólida con características principales
- **70-79 puntos:** Satisfactorio - Implementación básica funcional
- **60-69 puntos:** Necesita Mejora - Implementación incompleta pero funcional
- **0-59 puntos:** Insuficiente - Implementación deficiente o no funcional

### Criterios de Desempate:

1. Funcionalidades Core (Categoría 1)
2. Validaciones y Manejo de Errores (Categoría 2)
3. Persistencia de Datos (Categoría 3)
4. Arquitectura y Diseño (Categoría 4)

### Notas Importantes:

- **Cero en Funcionalidades Core:** Si falla completamente las funcionalidades principales, máximo 50% del total
- **Sin Persistencia:** Si no implementa persistencia de tareas, máximo 85% del total
- **Sin Validaciones:** Si no implementa validaciones básicas, máximo 80% del total
- **Plagio:** Código copiado sin entender resulta en 0 puntos automáticamente

---

## EJEMPLOS DE EVALUACIÓN

### Código Excelente (95 puntos):
```python
# Todas las funcionalidades implementadas con validaciones robustas
# Persistencia automática en JSON
# Type hints y docstrings completos
# Manejo exhaustivo de errores
# Separación clara de responsabilidades
```

### Código Bueno (82 puntos):
```python
# Funcionalidades principales implementadas
# Validaciones básicas presentes
# Persistencia implementada
# Alguna documentación
# Manejo básico de errores
```

### Código Satisfactorio (75 puntos):
```python
# Menu funcional con opciones básicas
# Calculadora y tareas funcionan
# Sin persistencia o validaciones limitadas
# Código funcional pero sin refinamiento
```

### Código Insuficiente (45 puntos):
```python
# Menu básico funciona
# Funcionalidades incompletas o con errores
# Sin validaciones significativas
# Sin persistencia
# Manejo pobre de errores
```

---

**NOTA FINAL:** Esta rúbrica evalúa tanto la funcionalidad como la calidad del código, priorizando las funcionalidades core pero reconociendo la importancia de las mejores prácticas de programación para un desarrollo profesional completo.