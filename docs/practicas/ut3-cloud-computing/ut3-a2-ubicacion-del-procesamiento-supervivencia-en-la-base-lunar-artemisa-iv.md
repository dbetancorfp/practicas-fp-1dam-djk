# UT3-A2 · Ubicación del procesamiento: Supervivencia en la Base Lunar «Artemisa-IV»

<a class="md-button md-button--primary" href="ut3-a2-ubicacion-del-procesamiento-supervivencia-en-la-base-lunar-artemisa-iv.pdf">&#x2B07; Descargar pr&aacute;ctica en PDF</a>

## 1. Resultado de aprendizaje, contenido y criterios de evaluación

### Resultado de aprendizaje
RA3. Identifica sistemas basados en cloud/nube y su influencia en el desarrollo de los sistemas digitales.

### Contenido
3. Edge computing y su relación con la nube.
4. Fog y Mist. Relación con la nube.
5. Ventajas y desventajas del cloud.

### Criterios de evaluación
* c) Se ha descrito el concepto de edge computing y su relación con la cloud/nube.
* d) Se han definido los conceptos de fog y mist y sus zonas de aplicación en el conjunto.

## 2. Agrupamiento
Equipos base heterogéneos de **3 a 4 personas** para el diseño cooperativo sobre tablero y la resolución de crisis en el aula, con **entrega individual** manuscrita (digitalizada posteriormente a PDF).

## 3. Contexto
Esta actividad se desarrollará mediante la metodología cooperativa **Lápices al centro** aplicada a un **Estudio de casos** gamificado con tablero físico y **Cartas de Crisis**, 100 % analógico (sin ordenadores ni teléfonos móviles).

**Escenario — Protocolo de emergencia en la Base Lunar «Artemisa-IV»:**
Sois el equipo de ingeniería de sistemas de la base lunar «Artemisa-IV». Hasta hoy, la base operaba bajo un diseño defectuoso: casi todos los sensores, cámaras y módulos enviaban sus datos en bruto directamente al Centro de Control en la Tierra (*Cloud*). Una tormenta solar inminente y el aumento de la actividad exterior amenazan con saturar el enlace satelital y provocar retrasos mortales en las respuestas críticas.

Disponéis de una arquitectura en cuatro niveles (**sensores/microcontroladores en esclusas**, **equipos de cómputo junto a los brazos robóticos**, **un coordinador de red local en la base** y **el Centro de Control en la Tierra**). Vuestra misión es rediseñar el mapa de procesamiento (**Mist → Edge → Fog → Cloud**), desplegar las cuatro cargas de trabajo en el tablero de la base y superar tres **Cartas de Crisis** lanzadas en directo por el docente antes de entregar vuestro informe técnico individual.

## 4. Objetivo de la actividad
Diseñar y justificar técnicamente una arquitectura de ubicación del procesamiento para una base lunar que describa con precisión el *edge computing* y su relación complementaria con la nube, y defina las capas *fog* y *mist* delimitando sus zonas de aplicación en el conjunto.

## 5. Enunciado de la actividad

**Sesión única — Duración total: 40 minutos.**
Durante las fases de debate y juego sobre el tablero, todos los bolígrafos deben permanecer apoyados en el centro de la mesa (*Lápices al centro*). Solo cuando el docente indique el cambio a redacción, cada integrante cogerá su bolígrafo y completará su cuadernillo individual en silencio.

### Fase 1 · Briefing de misión y preparación del tablero (4 minutos)
1. El portavoz del equipo lee en voz alta las *Instrucciones para la Mesa* y el escenario de la Base Lunar «Artemisa-IV».
2. El equipo despliega en el centro de la mesa el **Tablero A3 de la Base** (con las zonas *Mist, Edge, Fog y Cloud*) y coloca boca arriba las **4 fichas de cargas de trabajo**.

### Fase 2 · Ronda 1 «Lápices al centro»: Modelo de capas y relación Edge↔Cloud (11 minutos)
* **Debate sin escribir (5 min):** Con los bolígrafos en el centro, consensuad cómo funciona la jerarquía **Mist → Edge → Fog → Cloud**. Debatid la función y zona de aplicación de cada capa en la base, sus diferencias, dónde se ejecuta el procesamiento *edge* y cómo complementa al *cloud* sin necesidad de enviarle todos los datos en bruto.
* **Redacción individual (6 min):** Cada estudiante coge su bolígrafo y completa en su cuadernillo el esquema de capas, las definiciones de *Mist*, *Edge*, *Fog* y *Cloud* con sus zonas de aplicación y la explicación de la relación *Edge ↔ Cloud*.

### Fase 3 · Ronda 2 «Lápices al centro»: Despliegue en tablero, Cartas de Crisis y justificación (20 minutos)
* **Despliegue cooperativo en el tablero (5 min, sin escribir):** Colocad físicamente cada una de las cuatro fichas de carga en su capa correspondiente del tablero aplicando cuatro criterios: **proximidad al origen, tiempo de respuesta necesario, volumen de datos y conectividad**. Acordad también qué información (si procede) sube al siguiente nivel:
  * **Carga A:** Un sensor de presión en una esclusa comprueba un umbral de fuga y cierra localmente la compuerta de emergencia.
  * **Carga B:** Una cámara en un brazo robótico exterior analiza grietas en el casco y detiene de inmediato la perforación si detecta riesgo de rotura.
  * **Carga C:** El coordinador de red de la base agrega medidas de oxígeno, energía e incidencias de todos los módulos y prepara un resumen local.
  * **Carga D:** El Centro de Control en la Tierra conserva históricos de varias bases lunares y calcula tendencias de desgaste a largo plazo.
* **Test de estrés — Cartas de Crisis (5 min, sin escribir):** El docente revela en voz alta, una a una, las **3 Cartas de Crisis** para toda la clase (*Tormenta solar: Cloud offline 12 h*; *Lluvia de micrometeoritos: pico x3 de vídeo en cámaras*; *Auditoría de la Agencia Espacial: exigencia de históricos multi-base*). Cada equipo comprueba en 1 minuto si su diseño en el tablero sobrevive a cada crisis o si sufre un fallo crítico; si detectan un error, corrigen la posición de sus fichas antes de pasar a la redacción.
* **Redacción individual (10 min):** Cada alumno coge su bolígrafo y completa en su cuadernillo:
  1. La **tabla de ubicación de las cuatro cargas** (nivel *Mist/Edge/Fog/Cloud*, componente/zona, operación y datos enviados al siguiente nivel).
  2. La **justificación técnica** de las ubicaciones según los cuatro criterios (proximidad, respuesta, volumen y conectividad) y **una limitación técnica** demostrada de enviar todo el procesamiento directamente a *cloud*.

### Fase 4 · Auditoría de coherencia y cierre (*Debriefing*) (5 minutos)
1. El equipo realiza una comprobación cruzada rápida en voz alta: ¿coinciden las capas definidas en la Fase 2 con las ubicaciones de la Fase 3?, ¿queda clara la frontera entre *Mist*, *Edge* y *Fog*?, ¿se explica bien por qué la base sobrevivió (o habría fallado) ante las Cartas de Crisis?
2. Cada integrante realiza los ajustes esenciales en su cuadernillo individual y lo deja listo para digitalizar y entregar.

## 6. Material proporcionado al alumnado
* Apuntes impresos de UT3 «Cloud computing» (UT3-3 Edge computing y relación con la nube; UT3-4 Fog y Mist; UT3-5 Ventajas y desventajas del cloud).
* Hoja de *Instrucciones para la Mesa* (una por equipo).
* Tablero impreso en A3 de la Base Lunar «Artemisa-IV» y juego de 4 fichas recortables de cargas (uno por equipo).
* Baraja de 3 *Cartas de Crisis* (gestionada por el docente).
* *Cuadernillo del Alumno* individual en papel para cumplimentar a bolígrafo.

## 7. Entrega
Al finalizar la sesión, el cuadernillo manuscrito se digitalizará (escaneo legible) y se subirá al aula virtual como una única entrega individual.

Formato del documento: pdf.
Nombre del fichero: `tuNombre_Apellido1_Apellido2_UT3-A2.pdf`

## 8. Rúbrica

Puntuación máxima: **10 puntos** (4 puntos por CE + 2 puntos del apartado transversal).

| Apartado de la Actividad | Criterio Relacionado | Mal | Regular | Bien | Muy Bien | Excelente |
|---|---|---|---|---|---|---|
| Esquema de arquitectura, relación Edge↔Cloud y justificación técnica (Fases 2 y 3). | **CE 3c.** Se ha descrito el concepto de edge computing y su relación con la cloud/nube. | No describe *edge computing* ni explica su relación con la nube ni limitaciones del envío total a cloud. (0 pts) | Menciona el procesamiento cerca del origen, sin explicar correctamente cómo complementa a la nube ni justificar las limitaciones del cloud. (1 pt) | Describe *edge* y una relación general con la nube, pero omite algún criterio técnico relevante (proximidad, respuesta, volumen, conectividad) o la limitación de enviarlo todo a cloud. (2 pts) | Describe *edge* como procesamiento próximo al origen, explica su complementariedad con la nube y la limitación del cloud, con una imprecisión menor. (3 pts) | Describe con total precisión el procesamiento *edge*, su relación complementaria con la nube en la base lunar y justifica rigurosamente las cargas y la limitación de delegarlo todo a cloud. (4 pts) |
| Definiciones de capas y tabla de ubicación de las cuatro cargas (Fases 2 y 3). | **CE 3d.** Se han definido los conceptos de fog y mist y sus zonas de aplicación en el conjunto. | No define *fog* ni *mist*, ni sitúa sus zonas de aplicación ni las cargas de trabajo. (0 pts) | Nombra *fog* y *mist*, pero confunde sus zonas de aplicación o las mezcla con *edge*/*cloud*, ubicando mal la mayoría de las cargas. (1 pt) | Define de forma general *fog* y *mist*, pero ubica correctamente solo parte de las capas o deja imprecisa la relación entre ellas en la tabla de cargas. (2 pts) | Define *fog* y *mist* con claridad y asigna la mayoría de las cuatro cargas a zonas y flujos coherentes, con una imprecisión menor. (3 pts) | Define con rigor *fog* y *mist*, delimita sus zonas de aplicación en la base y ubica coherentemente las cuatro cargas indicando qué datos escalan al siguiente nivel. (4 pts) |
| Desempeño en *Lápices al centro* y Cartas de Crisis, coherencia interna y formato (Fases 1 a 4). | **Transversal.** Participación cooperativa, respeto a la dinámica analógica y presentación del entregable. | No respeta la dinámica (escribe durante el debate o no participa) y entrega un documento ilegible o fuera de formato. (0 pts) | Participación pasiva en el debate/tablero o ruptura ocasional de la norma; documento desordenado o mal nombrado. (0,5 pts) | Participa en el debate y tablero respetando la dinámica general, con incoherencias menores entre fases o presentación mejorable. (1 pt) | Colabora activamente en el despliegue y las crisis respetando los turnos; cuadernillo claro, coherente y en PDF bien nombrado con un detalle menor mejorable. (1,5 pts) | Participación ejemplar en el debate, tablero y resolución de crisis, respeto estricto a los tiempos y entrega en PDF limpio, legible y con nomenclatura exacta. (2 pts) |

<br>

|  | Se retrasa más de 5 días | Se retrasa entre 4 y 5 días | Se retrasa entre 2 y 3 días | Se retrasa 1 día. | Entrega en plazo |
|---|---|---|---|---|---|
| Entrega tarea en plazo | - 5 | - 3 | -2 | -1 | 0 |