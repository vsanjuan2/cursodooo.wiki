# 1. Estado del módulo

Estado creado un primer borrador el módulo con la vista inicial que permite crear nuevos presupuesto.

# 2. Temas pendientes

1. Asociar los presupuestos con fichas técnicas, utilizando la gestión de documentos. 
2. Arreglar la vista para que se vea de forma ordenada.


# 3. Problemas encontrados

## 2.1. Numeración de los presupuestos

Los presupuestos deben tener un único número que debe generarse de forma automática ya que es una referencia que se debe utilizar por el cliente a la hora de realizar el pedido.

Para implementarlo estoy utlizando el modelo ir.sequence.type, e ir.sequence.

Inicialmente funciona bien pero el problema es que aunque se no se grabe un presupuesto el contador avanza ya que funciona al cargar el modelo.

Para evitar eso he puesto la actulización del número del presupuesto en el método write para que genere el contador antes de grabar el formulario, y no al cargarlo.

Sin embargo no sé por qué motivo no consigo que funcione.

## 2.2. Pdb no me funciona.

No sé exactamente sí es por que el flujo de ejecución no pasa pero incluyo en el método write pdb.set_trace() y en ningún momento funciona el programa.

