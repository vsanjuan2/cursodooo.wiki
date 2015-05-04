Alumno :        Salvador Sanjuán

Título proyecto:    Ampliación gestión oportunidades de Odoo


# 1 Antecedentes

El sistema de seguimiento de oportunidades de OpenErp aún siendo muy completo tiene no soporta algunas características que la mayoría de los usuarios solicitan habitualmente.

Por otra parte existen algunas específicas asociadas a las empresas que trabajan por proyectos que se pueden aplicar a un ámbito bastante general.

En este caso en el proyecto interviene por un lado el equipo comercial en la identificación de la oportunidad y su seguimiento, y por otro la oficina técnica que desarrolla el proyecto. 

Ambos van de la mano, y el objetivo del proyecto es permitir mediante OpenErp realizar el seguimiento de ambos.

# 2 Objetivo.

Facilitar la gestión de las oportunidades recogiendo en la ficha de oportunidad toda la información referida a la misma, incluyendo entre otros:

Contactos del cliente asociados a la oportunidad. ( más de un contacto por oportunidad). Actualmente solo se puede registrar un cliente.
Personal de la empresa relacionada con la misma. ( más de un interlocutor).
Subcontratistas o proveedores.
Registrar tareas/acciones realizadas asociadas al cliente.
Llamadas o correo enviados relacionados con la misma.
Presupuestos, fichas técnicas y prototipos. Registra la información de los presupuesto, fichas técnicas, y prototipos enviados al cliente.
Modificar el color de las oportunidades si no se ha registrado ninguna acción o llamada en un plazo determinado, y enviar una aviso al responsable.
Sincronizar el correo para asegurarse que se puede asociar un determinado correo recibido con una oportunidad.
Elaborar informe resumen del estado de la cartera de proyectos.

# 3 Modelos y relaciones

## 3.1 Oportunidad
Modelo es crm.lead . 
## 3.2 Contactos  del cliente, empresa y proveedores

Todos contactos heredan de res.partner. Dada la cantidad de campos existentes no parece necesario añadir ninguno más. Por otra parte el módulo debe utilizar los contactos de la empresa.

Para evitar descoordinación siempre habrá un responsable de la oportunidad único, aunque puede cambiar en el tiempo.

La relación de cada oportunidad con res.partner será de uno a varios. En la actualidad es de uno a uno.
## 3.3 Llamadas 
Existe un modelo denominado crm.phonecall que tiene una relación many2one con cada Oportunidad. En la vista actual no se pueden visualizar desde la oportunidad las llamadas registradas asociadas a esa oportunidad.

Modificar la vista añadiendo una pestaña para poder ver el registro de llamadas.

## 3.4 Acciones
En el módulo de de projects existe un modelo project.task 



Existe un modelo denominado project.task que puedo utilizar para asignar tareas a la oportunidad.

Generalmente las tareas serán modificaciones al proyecto o revisiones del presupuesto según solicitud del cliente o del departamento comercial.

Cada tarea se asocia a una única oportunidad. (One2One).
Por su parte una oportunidad puede tener varias tareas. (one2many).

Nota:

Otra alternativa es asignar un proyecto a una oportunidad. La ventaja de tratarlo como un proyecto es que se le puede asignar tareas, y documentos. 

De ésta manera elimina parte de los requerimiento anteriores. También se podría realizar un mixin creando un nuevo modelo que combina los dos anteriores o utilizar los proyectos para realizar el seguimiento de oportunidades, y pudiendo asignar horas.

## 3.5 Presupuestos 

Los presupuestos se caracterizan por un una fecha, validez y llevan siempre asociada una ficha técnica. Una vez preparado un presupuesto se envía al cliente generando un pdf.

Con los datos del cliente asociado a la oportunidad genera un pdf que es enviado al cliente y queda registrado en la ficha de la oportunidad con la versión.

# 4 Fases del proyecto

## 4.1 Modelo presupuestos

Crear un modelo de oportunidades básico ( no heredado de crm)  y otro de presupuestos. 
Validar la comprensión del funcionamiento de Openerp.
Crear un reporte.
Evaluar si se crea en módulo aparte o modificar el modelo principal.
Añadir modelo crm los presupuestos.

## 4.2 Presupuestos y documentos

Registrar documentos en cada oportunidad.
Asociar documentos ( FT o archivo ) al presupuesto.
Modificar el reporte del presupuesto.

## 4.3 Añadir contactos a la ficha de oportunidad
Experimentar con el modelo crm.
Añadir contactos clientes, empleados, y proveedores en modelo.
Modificar la vista con una pestaña para cada uno.

## 4.4 Tareas y documentos
Añadir documentos a las oportunidades.
Poner un botón que permite añadir un documento a la oportunidad.
Modificar los presupuestos para poder adjuntar documento seleccionado.

## 4.5 Avisos tareas
Generar avisos cuando a una oportunidad no se le haya actualizado durante un determinado tiempo, estableciendo tiempo máximo, para llamadas a cliente, actividades o cambios de etapa.
Estudiar posibilidades en OpenErp7 para controlar determinados eventos y disparar alarmas. Alternativa: Crear un método que se lance a diario de forma automática y revise cada una de las oportunidades.
Modelo de datos. Ver que campos de fecha y registros de modificaciones se pueden revisar en Odoo.

## 4.6 Elaborar informe resumen
Diseñar el informe que permita visualizar la cartera de oportunidades, estado, y avance.
Query.
Informe.


