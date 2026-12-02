# Trabajo Final – AI Automation
## Caso Practico - Implementacion de automatizacion en empresa Bosco Di Betulle

### 1. Introducción y motivación
Elegí el modelo de negocio de Bosco Di Betulle para desarrollar mi trabajo final, ya que trabajo en la empresa y me pareció una oportunidad para aplicar los conocimientos adquiridos durante el curso, aportando simplicidad y velocidad en la administración de pedidos y en la gestión diaria del stock.

### 2. Problemática actual
**Gestión de pedidos**
Actualmente, los pedidos se reciben y gestionan manualmente a través de WhatsApp. Nuestros principales clientes son distribuidoras y comercios de gran tamaño.
Considero que incorporar una automatización que permita a los clientes realizar consultas sobre productos, verificar su disponibilidad y registrar solicitudes de pedidos sería sumamente ventajoso para la empresa, reduciendo las tareas administrativas repetitivas.

**Gestión de producción y stock**
Actualmente, el registro diario de producción se realiza en papel, para luego volcar esa información en una planilla.
Uno de los problemas que se presenta es que, cuando se realiza alguna producción fuera del horario habitual de carga, puede ocurrir que alguien se olvide de registrarla. Esto genera diferencias en las planillas de totales de stock semanal.
Por este motivo, decidí complementar un asistente comercial con un circuito de registro de producción, que permita actualizar el stock directamente mediante un formulario, evitando la doble carga de información y reduciendo la posibilidad de errores humanos.

### 3. Objetivos y alcance del proyecto
El objetivo principal del proyecto es simplificar y agilizar la gestión de pedidos y el registro diario de producción de la empresa, utilizando las herramientas aprendidas.

Decidi dividir el desarrollo en tres circuitos de trabajo:
- **Asistente comercial:** Permite atender consultas de clientes, brindar información sobre los productos, consultar su disponibilidad y registrar solicitudes de pedidos para su posterior validación.
- **Base de conocimiento (RAG):** La incorporación de RAG, permite que el asistente obtenga información propia de la empresa, evitando que las respuestas dependan exclusivamente del conocimiento del modelo de IA.
- **Gestión de producción y stock:** Esto nos va a permitir registrar la producción diaria mediante un formulario, actualizar automáticamente el stock y mantener un historial de los movimientos realizados, para que el asistente comercial, pueda tener informacion actualizada.

En esta primera etapa decidí mantener la intervención humana en la confirmación definitiva de los pedidos. El asistente registra las solicitudes, pero no confirma fechas de entrega, reserva ni descuenta mercadería del stock. Con esto busco complementar el trabajo de las personas y no reemplazar su capacidad de decisión.





YA ESTABA ESTO
# TrabajoFinal

Trabajo Practivo Final - Carrera Ai AUtomation - Coderhouse - Noviembre 2026

## Tecnologías utilizadas
* Lenguaje o framework 1
* Lenguaje o framework 2

## Instalación

1. Clona este repositorio en tu máquina local:
   ```bash
   git clone https://github.com
   ```
2. Entra a la carpeta del proyecto:
   ```bash
   cd nombre-del-proyecto
   ```
3. Instala las dependencias necesarias:
   ```bash
   npm install
   ```

## Uso
Explica brevemente cómo iniciar la aplicación o muestra un ejemplo de ejecución.

## Carpetas del sistema
1. productos.csv (Es el catálogo maestro. Cada producto tiene un código único, presentación y precio)
2. stock.csv (Contiene el stock inicial de cada producto. Después, el stock disponible se calcula a partir de ese valor y de los movimientos registrados.)
3. movimientos.csv (Registra las entradas por producción, las salidas por pedidos confirmados y los ajustes.)
4. pedidos.csv (Registra los pedidos recibidos desde Telegram, incluso aquellos que todavía no fueron confirmados.)
5. base_conocimiento.md (Informacion general de la empresa)

## Autor
* **Tu Nombre** - [Perfil de GitHub](https://github.com)
