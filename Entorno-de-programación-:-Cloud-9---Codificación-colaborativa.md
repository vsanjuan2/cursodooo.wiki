El proyecto además está en Cloud 9 que es un entorno que permite trabajar de forma simultánea en el proyecto en un entorno de desarrollo.

Podéis acceder a través de https://ide.c9.io/vsanjuan2/openerp7

He tenido que instalar el servidor de Odoo en el directorio opt/openerp que no se puede acceder desde el IDE de Cloud 9.

Cloud 9 ya tiene instalado postgres, y solo hay que activar el servicio sudo service postgresql start , y dar de alta el usuario de openerp.

Para solventar el problema sincronizo los cambios mediante rsync después de revisarlos en el editor. Por ejemplo para el módulo actual utlizo:

rsync -avzh workspace/mis_modulos/budgets  /opt/openerp/mis_modulos/

Para arrancar el servidor tengo que entrar en el usuario openerp rsync -avzh workspace/mis_modulos/budgets  /opt/openerp/mis_modulos/

 y arrancar el servidor con ./openerp-server --addons=addons,mis_modulos --update=budgets,mi_modulo --log-level=info --debug  --xmlrpc-port=8080 --logfile=/var/log/openerp.log  -s

Entre otras cosas Cloud 9 solo admite utilizar el puerto 8080 para test en desarrollo.
