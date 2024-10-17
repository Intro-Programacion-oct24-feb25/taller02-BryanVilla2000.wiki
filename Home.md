Pasos:
1° Iniciamos el git bash con los comandos:

     git config --global user.name "mi nombre"

     git config --global user.email "email de github"

2° Creamos la carpeta en donde clonaremos los archivos de github
![image](https://github.com/user-attachments/assets/f62823d1-3f68-4c85-b5c8-23703b8a2c26)

3° Entramos a la carpera creada por medio de la aplicación git bash

4° Dentro de la Carpeta creada clonamos la carpeta de github con el comando

     git clone https://github.com/Intro-Programacion-oct24-feb25/taller02-BryanVilla2000.git
![image](https://github.com/user-attachments/assets/6ad41476-a6a5-4628-98da-79ff5eb1ab14)


5° Dentro de la carpeta clonada Creamos un proyecto con el IDE de programación Netbeans, llamado proyecto01
![image](https://github.com/user-attachments/assets/89ffeb4d-1881-40c2-9ec4-04ebaaa80de1)


6° En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, dentro del método main 

     System.out.println("Ejemplo de Java Manejado desde GitHub Versionado a través de Git Creado por <ubicar su usuario de github");
![image](https://github.com/user-attachments/assets/a3ab67fc-ad8c-4b09-8e00-0e43531c771d)

7° Regresamos a git-bash

8° Ejecutar el comando

     git status

![image](https://github.com/user-attachments/assets/8ad9373e-aee3-41a4-8639-a93ea7e1632c)

9 Ejecutar el comando
10° Para subir los archivos a github ejecutamos el comando 

     git add .
![image](https://github.com/user-attachments/assets/2377641b-d0e7-43dc-8e9d-84cb278b262e)

11° Agregamos un comentario con el comando

     git commit -a -m "primer commit"
![image](https://github.com/user-attachments/assets/aa448f49-1d78-4697-ad4e-a066305b27b7)
 

12° Posteriormente ejecutamos el comando 

     git push
![image](https://github.com/user-attachments/assets/207af6b0-8f6a-44f6-9f83-89714b24cc24)

13° En caso que nos solicite ingresar nuestro token generado anteriormente lo ingresamos 

14° Verificamos si en nuestro github  se subieron los archivos correctamente 
![image](https://github.com/user-attachments/assets/f5f57968-99c4-45a5-a2f9-a6797120d7d6)

