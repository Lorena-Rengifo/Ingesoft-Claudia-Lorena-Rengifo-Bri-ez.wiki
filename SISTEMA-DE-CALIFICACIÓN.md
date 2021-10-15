1: Introducción

En años atrás cuando la mayoría de los procesos se manejaban de manera manual, se empezó a ver la necesidad de automatizar muchos de estos procesos, debido a que las tareas manuales podían ocasionar perdidas de información o falta de claridad de las mismas, por lo que en la actualidad se ha intentado sistematizar y mejorar por este medio la recolección y base de datos de la información.

Uno de esos sistemas de información que se empezó a sistematizar son las bases de datos de las instituciones educativas las cuales almacenan información personal e importante de los administrativos, profesores y estudiantes, que permiten tener el control de las personas involucradas en el proceso educativo de una determinada institución además se manejan plataformas para llevar un orden en el proceso de calificación de los estudiantes.

Actualmente en la Universidad Tecnológica de Pereira, que será la institución involucrada en la metodología de investigación del presente documento, cuenta con diversas bases de datos incluida el sistema de calificación que tanto estudiantes y docentes manipulan para llevar el desarrollo educativo de los estudiantes en cuestión.

Con base a la necesidad encontrada de mejorar el sistema de notas actual se realizará un sistema de calificación que muestra al instante las calificaciones de cada estudiante por asignatura y ayuda tanto a los docentes y administrativos a diligenciar de manera fácil la información requerida para el funcionamiento del sistema.

1.1 Objetivo: Realizar una investigación a profundidad para poder determinar cuales son los puntos de mejora para el sistema de calificación actual de la universidad (Objetivo del documento).

Objetivo del proyecto: Realizar un sistema de calificación el cual permite expresar los resultados de evaluación teniendo delimitaciones precisas, tanto para docentes, alumnos y administrativos.

1.2 Alcance: 

-Desarrollar diagrama de BPMN que permite el modelado de procesos del negocio

-Diagrama de actividades que representa de manera grafica un algoritmo o proceso

-Historias de usuario que representa un requisito en una o dos frases utilizando el lenguaje común del usuario.

-Desarrollar un modulo de administración de usuarios (Docentes, Estudiantes y Administradores), autenticación, administración de programas académicos, administración de asignaturas, relación de docentes y asignaturas, configuración de notas, diligenciar notas, consultar notas y reportes.

-Realizar documentación, pruebas y despliegue del proyecto.

1.3 Definiciones, acrónimos y abreviaturas: 

-BPMN: Business Process Model and Notation (Modelo y notación de Procesos de Negocio.

-Modulo: Patrón de diseño utilizado para implementar el concepto de módulos de software.

1.4 Referencias: Enumere todos los documentos al que hace referencia el documento de visión. Identifique cada documento por el título, número de informe (si procede), fecha y organización de publicación. Especifique los orígenes desde los cuales los lectores pueden obtener las referencias; los orígenes están idealmente disponibles en RM o en otros repositorios en línea. Esta información puede ser proporcionada en relación con un apéndice u otro documento.

2: Posicionamiento

2.1 Oportunidad de negocio: Se desarrolla un sistema base de calificación de notas el cual se podrá adaptar a las necesidades o mejoras que son requeridas por las diferentes instituciones que harán uso del sistema, es decir el sistema es adaptable a los requerimientos de cada institución.

2.2 Declaración de problema: El problema de la digitación manual afecta a las instituciones educativas. El impacto del problema es automatizar el sistema de calificación llevando un control de la información. Una solución eficaz sería incluir la información pertinente de cada uno de los estudiantes, docentes y administrativos en bases de datos para llevar el control de las notas respecto a cada alumno y asignatura y de esta manera ir evaluando la evolución de cada estudiante.

2.3 Declaración de posición de producto: Para la Universidad Tecnológica de Pereira, que logrará automatizar y mejorar el sistema existente. El sistema de calificación es un sistema desarrollado por la línea de la ingeniería del software que automatiza y mejora los sistemas actuales de la Universidad para las calificaciones de los estudiantes. A diferencia del sistema actual, nuestro producto cuenta con parámetros nuevos que fueron requeridos por el cliente el cual permite una digitación y desarrollo de la asignatura eficiente para que así mismo las notas sean mostradas en tiempo real.

3: Descripciones de la parte interesada y del usuario

Según el prototipo que se esta desarrollando y/o el producto que se va ha ofrecer el segmento de mercado demográfico nos permite visualizar los parámetros y requerimientos solicitados por el cliente.

3.1 Datos demográficos del mercado: En el sector educativo la evaluación es parte inseparable a este proceso y se encuentra presente desde el mismo momento de la planeación para medir el proceso académico.

El sector educativo es uno de los factores más influyentes en el progreso y avance de los estudiantes. Además de proveer conocimientos, la educación enriquece muchos ámbitos de la vida.

3.2 Resumen de la parte interesada: 

Nombre: Sector educativo (Universidad Tecnológica de Pereira).

Representaciones: Área de tecnología y sistemas

Rol: Cliente

3.3 Resumen de usuario: 

Nombre: Administrativos

Descripción: Autenticarse, Ingresar a bases de datos a los docentes y estudiantes, asignación de docentes a cada asignatura y realizar consultas.

Parte interesada: A01.

Nombre: Docentes

Descripción: Autenticarse, Ingresar a bases de datos de estudiantes, digitar notas con su respectivo promedio y realizar consultas.

Parte interesada: D02.

Nombre: Estudiantes

Descripción: Autenticarse y consultar notas.

Parte interesada: E03.

3.4 Entorno de usuario: Los usuarios en cada actividad pasan aproximadamente 20 min, pero esta situación cambia de acuerdo a el usuario ya que el estudiante se demora menos porque solo realizan consultas. El entorno cuenta con limitaciones porque los usuarios necesitan dispositivos móviles o computadores.

3.5 Perfiles de parte interesada: 

Representante: La persona con la más alta responsabilidad en la empresa su visión le permite definir el propósito y la misión de la organización.

Descripción: mantener las relaciones con los inversores y accionistas, identificar y fijar las prioridades según el periodo; y definir las estrategias globales de la compañía.

Tipo: CEO (Director ejecutivo)

Responsabilidades: 

Tener el desarrollo a tiempo, conservando el presupuesto y los requisitos de calidad definidos.

Terminar el proyecto con los recursos concedidos.

Coordinar los esfuerzos generales del proyecto ayudando a cada uno de sus integrantes a cumplir sus objetivos particulares. Al final, se cumplirá el objetivo general.

Cumplir con éxito las diferentes fases del proyecto, utilizando herramientas de administración.

Cumplir con las expectativas del cliente.

Criterios de éxito: : los proyectos poseen varios criterios y factores que permiten que sean exitosos en este caso los criterios de éxito son evaluados de la siguiente manera: Alcance, Costo, tiempo y satisfacción del cliente.

Implicación: 

-Analistas: habilidad de poder estudiar un problema de una complejidad determinada, descomponiendo el problema en subproblemas de menor complejidad. De esa forma, la solución del problema completo se obtiene como la suma de las soluciones de los subproblemas de menor complejidad.

-téster: Ser un buen programador en el lenguaje seleccionado, y tener experiencia en el desarrollo de sistemas.

 • Conocer bien la metodología de diseño utilizada.

 • Ser sistemático en las revisiones de código y resultados de los test.

-Documentador: Durante el proceso de desarrollo de software, se genera una gran cantidad de documentación. Dicha documentación debe ser almacenada en el repositorio del proyecto. La documentación sirve, entre otras cosas, para conocer la historia del proyecto.

Entregables: Documentación, pruebas y despliegue del proyecto.

Comentarios o problemas: Mala conexión a la red y sistema operativo.

4: Visión general del producto

4.1 Perspectiva del producto:  Capturar los requisitos funcionales del sistema y expresarlos desde el punto de vista del usuario. Guiar todo el proceso de desarrollo del sistema de información.


4.2 Resumen de capacidades: 

La satisfacción del cliente mejora porque todo lo requerido queda contemplado: Cualquier problema relacionado con incompatibilidades relacionadas con el paso del tiempo, se notifica de forma automática.

Aprender con facilidad el manejo del sistema ayuda al personal de soporte a identificar rápidamente los arreglos y soluciones conocidos.

4.3 Suposiciones y dependencias: si el modulo de autenticación no se encuentra disponible el documento visión deberá ya que sin el ningún usuario tiene acceso a la información. 

4.4 Coste y precios: La documentación y despliegue del proyecto son relevantes para el éxito del proyecto, en función de la naturaleza del sistema.

4.5 Concesión de licencia e instalación: Los requisitos de instalación también pueden afectar a la codificación o crear la necesidad de software de instalación independiente.

5: Características del producto

5.1 Característica 1. Definir protocolos para asignar y evaluar actividades. Nótese que durante el proyecto, será necesario redefinir tareas, y con ello, miembros del equipo deberán alterar su carga de trabajo para realizarlas.

5.2 Característica 2. Disminuir el esfuerzo de corregir errores en secciones del código que se encuentran deficientes, remplazando secciones cuando se descubren técnicas más confiables, funcionales o eficientes.

6: miento, la solidez, la tolerancia a fallos, la usabilidad y características similares que la característica establecida no dRestricciones

-Un diseño debe considerar interfaces que reduzcan la complejidad de conexiones entre módulos y con el ambiente externo.

-Un diseño debe conducir a módulos, que muestren características funcionales independientes.

7: Rangos de calidad

*Asegurarse que los diseñadores seleccionaron la metodología apropiada y que el producto final cumple con los requisitos de rendimiento, diseño y verificación.

*Asegurarse que la documentación cumple con el estándar utilizado durante el desarrollo del producto de software.

*Asegurarse que el plan es creado y se cumple.

*Asegurarse que la especificación de requisitos es una representación correcta y completa de las expectativas del cliente, y que es suficientemente clara para el equipo de desarrollo, especialmente para los diseñadores.

8: Requisitos de documentación

8.1 Notas del release y archivo Léame: las notas del release o el archivo Léame abreviado pueden incluir una sección de novedades, una discusión de cuestiones de compatibilidad con releases anteriores y alertas sobre instalación y actualización. 

8.2 Ayuda en línea: Muchos equipos encuentran que el desarrollo de un sistema de ayuda en línea es un proyecto dentro de otro que se beneficia la gestión y planificación del alcance desde el inicio del proyecto.

8.3 Guías de instalación: un documento que incluye instrucciones relativas a la instalación, la configuración y la actualización que forma parte de la oferta de la solución completa.

8.4 Etiquetado y empaquetado: Esta sección define las necesidades y los tipos de etiquetado que deben incorporarse en el código. Los ejemplos incluyen avisos de copyright y patentes, logotipos corporativos, iconos estandarizados y otros elementos gráficos.

