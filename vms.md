# Cuestionario Práctico - Máquinas Virtuales, Docker y GitHub Actions

## Alumno: Micaela Ortiz 
## Fecha: 16/4/2026

---

###  Máquinas Virtuales

1. ¿Qué es una máquina virtual y para qué se utiliza?
    Una maquina virtual es una computadora dentro de otra, sin afectar la fisica , se utiliza para probar sistemas o programas.
2. Nombrá dos diferencias entre una máquina virtual y una computadora física.
  La virtual va a depender de la fisica, la fisica no.La virtual usa recursos compartidos, la física tiene recursos propios. 

3. ¿Qué función cumple un hipervisor?
  Es el programa que crea y administra las máquinas virtuales.

4. Mencioná dos programas que permitan crear máquinas virtuales.
  VirtualBox y VMware.

5. ¿Qué significa asignar 4 GB de RAM a una máquina virtual?
   Significa que la VM va a usar 4 GB de la memoria de la compu fisica.

6. ¿Qué es una imagen ISO y para qué sirve?
   Es un archivo con un sistema operativo y sirve para instalarlo en una vm.

7. ¿Para qué se utiliza SSH al conectarse a una máquina virtual Linux?
    Se ultiza para conectarse y manejar la VM desde otra compu por consola.

8. Escribí el comando para conectarte por SSH al usuario `admin` en la IP ``192.168.1.50 ``
    ssh admin@192.168.1.50
9. ¿Qué significa que una máquina virtual sea efímera?
    Significa que se borra o se reinicia y no guarda cambios.
  
10. ¿Qué ventaja tiene usar snapshots en una VM?
   La ventaja es que podés volver a un estado anterior si algo falla.
    
---

###  Docker

11. ¿Cuál es la diferencia entre imagen Docker y contenedor Docker?
    La diferencia es imagen docker es como una plantilla forma o base , el contenedor es la ejecución de esa imagen.

12. ¿Qué comando muestra los contenedores en ejecución?
    Docker ps 

13. ¿Qué comando muestra todos los contenedores, incluso detenidos?
    Docker ps -a 

14. ¿Qué comando se usa para descargar una imagen de Ubuntu?
    Docker pull ubuntu

15. ¿Qué comando crea y ejecuta un contenedor Ubuntu interactivo?
    Docker run -it ubuntu

16. ¿Qué significa mapear el puerto `8080:80`?
    Que el puerto 8080 de mi compu apunta al 80 del contenedor.

17. Nombrá tres estados posibles de un contenedor Docker.
    detenido,encendido,pausado

18. ¿Qué comando detiene un contenedor llamado `webapp`?
     Docker stop webapp

19. ¿Qué comando elimina un contenedor llamado `mysql-db`?
    Docker rm mysql-db
20. Escribí un ejemplo simple de `docker run` con nginx exponiendo puerto 8080.
    Docker run -d -p 8080:80 nginx

---

## GitHub Actions

21. ¿Qué es GitHub Actions?
    Es una herramienta para automatizar tareas en GitHub.

22. ¿Para qué sirve un archivo YAML en GitHub Actions?
    Para escribir los pasos del workflow.

23. ¿En qué carpeta se guardan los workflows?
    .Github/workflows

24. ¿Qué evento ejecuta un workflow cuando se hace push al repositorio?
    El push es cuando subo cambios al repositorio. En GitHub Actions sirve como evento que ejecuta automáticamente el workflow cuando se hacen esos cambios.

25. ¿Qué hace la action `actions/checkout`?
   Descarga el código del repo.

26. ¿Qué hace la action `actions/setup-node`?
   Configura Node.js en el workflow. 

27. ¿Para qué sirve automatizar tests en CI/CD?
    Para detectar errores automáticamente.
    

28. Escribí una estructura mínima de workflow con `push`.
name: test
    on: push

    jobs:
      build:
         runs-on: ubuntu-latest
         steps:
           - uses: actions/checkout@v3

29. ¿Qué ventaja tienen las runners efímeras?
    Las runners efímeras son máquinas que se crean y se eliminan en cada ejecución. La ventaja es que siempre están limpias, no guardan errores anteriores y hacen que el proceso sea más seguro.

30. ¿Qué pasaría si falla un test en el pipeline?
    Cuando estás usando GitHub Actions,se ejecutan pasos (instalar, testear, build, etc),si uno falla por ejemplo un test se corta todo ahí no sigue con los siguientes pasos.
---

## Práctica

31. Escribí el comando para crear una carpeta llamada `proyecto_vm`.
    mkdir proyecto_vm
32. Escribí el comando Linux para entrar en esa carpeta.
    cd proyecto_vm
33. Escribí el comando para crear un archivo llamado `app.js`.
   touch app.js
34. Escribí un Dockerfile mínimo usando Node.js.
   FROM node:18
   WORKDIR /app
   COPY . .
   RUN npm install
   CMD ["node", "app.js"]

35. Escribí un workflow de GitHub Actions que ejecute `npm install` y `npm test`.
  name: node test

on: push

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm install
      - run: npm test
---