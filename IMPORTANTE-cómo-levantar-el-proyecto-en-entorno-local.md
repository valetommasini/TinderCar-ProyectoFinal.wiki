Una vez CLONADO el proyecto del main:

1) Crear base de datos en mysql con el nombre: pruebaback (para que coincida con la base de datos con la que esta conectada el proyecto)
create database pruebaback;

1.1) Agregue la base de datos que utilizamos de prueba, se puede importar desde mysql.

2)cambiar en settings.py el usuario y contraseña (linea 151 y 152) que pertenezcan a tu base de datos:  'USER' : 'root',
                                                                                                        'PASSWORD' : ''

3)fijarse por las dudas que el local host coincida con el local host establecido en settings.py (linea 113) 

4)En la terminal del backend realizar los siguientes comandos: 
1. python manage.py makemigrations backend1
2. python manage.py migrate
3. python .\manage.py runserver

4)en la terminal del FrontEnd_TinderCar realizar los siguientes comandos:
1.npm install
2.ng serve --open