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

### 4. Arquitectura y funcionamiento de la solución

Para el desarrollo del proyecto decidí integrar los tres circuitos dentro de un mismo workflow, diferenciándolos mediante colores y notas descriptivas para facilitar su identificación y mantenimiento.

4.1. Arquitectura general

![Arquitectura general del workflow](Documentacion/Capturas/35_Workflow_Arquitectura_Final.png)

4.2. Asistente comercial

![Asistente comercial](Documentacion/Capturas/36_Workflow_Asistente_Comercial.png)


Para la implementación del asistente comercial utilicé Telegram como canal de comunicación con los clientes.

Si bien actualmente la empresa trabaja con WhatsApp, para el desarrollo y las pruebas del proyecto decidí utilizar Telegram por su facilidad de implementación.

El asistente recibe las consultas de los clientes y mediante un agente de IA, determina qué herramientas debe utilizar para responder o realizar una operación.

#### Las principales funcionalidades son:

- Responder consultas comerciales.
- Validar los datos del cliente.
- Consultar la disponibilidad de productos.
- Registrar solicitudes de pedidos en Google Sheets.
- Informar al cliente ante inconvenientes técnicos.
  
#### 4.3. Indexación de la base de conocimiento (RAG)

Para que el asistente pueda responder consultas relacionadas específicamente con la empresa, incorporé una base de conocimiento almacenada en GitHub.

##### 4.3.1. Diseño del circuito de indexación

Antes de implementar este circuito en n8n, realicé un diagrama para comprender mejor el funcionamiento y la relación entre los distintos componentes del RAG.

![Diagrama de implementación RAG](Documentacion/Diagrama%20Implementacion%20RAG.png)

##### 4.3.2. Implementación en n8n

![Indexación RAG](Documentacion/Capturas/37_Workflow_Indexacion_RAG.png)   

El funcionamiento del circuito es el siguiente:

- Inicio manual del proceso de indexación.
- Obtención del archivo base_conocimiento.md desde GitHub mediante HTTP Request.
- Preparación del documento mediante Default Data Loader.
- División del texto en fragmentos de 500 caracteres, con una superposición de 100 caracteres.
- Generación de embeddings mediante Cohere.
- Almacenamiento de los documentos y sus vectores mediante Simple Vector Store.

Una vez finalizada la indexación, el agente de IA puede consultar esta información mediante la herramienta RAG incorporada al asistente comercial.

La indexación se realiza manualmente cuando se necesita cargar o actualizar la información de la empresa.

Una de las limitaciones de esta implementación es que el almacenamiento vectorial se realiza en memoria, por lo que puede ser necesario volver a ejecutar la indexación.

#### 4.4. Gestión de producción y stock

![Gestión de producción y stock](Documentacion/Capturas/38_Workflow_Produccion_Stock.png)

Para resolver la problemática del registro diario de producción, desarrollé un formulario web que permite ingresar los datos directamente desde una computadora de la empresa, sin necesidad de tener acceso a las planillas de Google Sheets.

El acceso al formulario está protegido mediante Basic Auth.

Los datos que se solicitan son:

- Fecha de producción.
- Producto.
- Cantidad de estuches producidos.
- Número de lote.
- Fecha de vencimiento.
- Observaciones (opcional).

El circuito valida los datos ingresados, verifica la existencia del producto y controla que el movimiento no haya sido registrado anteriormente.

Una vez realizadas estas validaciones, registra el movimiento de producción, actualiza el stock y deja constancia de la operación en una planilla de movimientos, permitiendo mantener un historial de la producción.

De esta manera, el stock actualizado queda disponible para las consultas que realiza el asistente comercial.

Para este circuito decidí no utilizar inteligencia artificial, ya que las operaciones pueden resolverse mediante reglas, condiciones y cálculos previamente definidos.

### 5. Justificación del ROI

Actualmente se reciben aproximadamente 30 pedidos semanales, cuya gestión demanda entre 10 y 15 minutos por pedido. Con esta automatización, estimo que ese tiempo podría reducirse a 5 minutos, ya que algunas tareas deberán seguir realizándose en forma manual.

Tomando en cuenta también la carga diaria de producción y el control semanal de stock, estaríamos hablando de un ahorro aproximado de 225 horas anuales.

Considerando un costo aproximado de $15.000 por hora de trabajo administrativo, esto representaría unos $3.375.000 al año.

Para el desarrollo de este proyecto, estime una dedicación de 50 horas de trabajo y una vez implementado, unas 2 horas mensuales de mantenimiento. Sin tener en cuenta mejoras y nuevas funcionalidades.

En cuanto a los servicios utilizados, actualmente el único costo previsto es el de n8n Cloud (USD 20 mensuales), siempre y cuando podamos mantenernos dentro de los límites gratuitos de los demás servicios, dado que el volumen no es considerable.

Teniendo en cuenta estos valores, el costo total del primer año sería de aproximadamente $1.500.000, con un ROI estimado del 125 % y una recuperación de la inversión inicial en 3 o 4 meses.

Obviamente, esto dependerá del grado de utilización de la automatización, del ahorro real de tiempo y de los costos de los servicios a futuro. Para que el proyecto resulte rentable durante el primer año, deberíamos superar las 100 horas de ahorro.

Además del beneficio económico, considero importante la reducción de errores humanos y la posibilidad de brindar atención al cliente fuera del horario habitual de trabajo, ya que el agente estaria operatuvo 24/7.

### 6. Modelo Local o Nube 
Inicialmente, pensé en implementar este proyecto en forma local, utilizando n8n con Docker. De esta manera tendría un mayor control sobre la infraestructura y la privacidad de la información.

Este proyecto tiene potencial de crecimiento en funcionalidad, pero para poder implementar modelos de IA en forma local, necesitaría contar con hardware lo suficientemente potente para brindar una respuesta ágil y rápida al cliente.

Además, tendría que contar con una conectividad estable, infraestructura de respaldo y preferentemente, salidas a internet redundantes.

La falta de disponibilidad es una contra enorme en el trato con el cliente.

Si bien en este proyecto se manejan datos personales de clientes e información comercial, no existen requerimientos específicos que obliguen a realizar una implementación local.

Por estos motivos, considero que la mejor alternativa en cuanto a costo/beneficio para este proyecto es utilizar una infraestructura en la nube, que permita brindar atención al cliente las 24 horas y escalar de acuerdo a las necesidades del negocio, sin realizar una inversión inicial en hardware.

En cuanto al modelo de IA, opté por utilizar GPT-OSS-120B a través de Groq, teniendo en cuenta que su velocidad de respuesta era suficiente para este modelo y permitiendo además trabajar inicialmente sin costo.

Para la implementación del RAG, utilicé el modelo de embeddings multilingüe de Cohere, adecuado para trabajar con nuestra base de conocimiento en castellano.

Obviamente, esta elección deberá reevaluarse en función del crecimiento del negocio, los límites de consumo de los servicios gratuitos y la dependencia de proveedores externos.

### 7. Justificación del uso de un AI Agent

Si bien parte de este proceso podría resolverse utilizando nodos simples de IA, decidí utilizar un AI Agent debido a la dinámica que puede tener una conversación con un cliente. El agente debe interpretar la intención del cliente, decidir qué herramientas utilizar y en función de los resultados obtenidos, determinar cómo continuar con la operación.

Resolver esta misma dinámica mediante nodos simples de IA implicaría definir previamente una mayor cantidad de condiciones y caminos dentro del workflow.

Por el contrario, para el circuito de producción y actualización de stock, no consideré necesario utilizar IA, ya que se trata de un proceso que responde a reglas previamente establecidas.

