# Docker-II

### Ejercicio 1

- Crea una imagen de Docker basada en `php:8.0-apache` que copie el contenido de un archivo `index.html` en la carpeta `/var/www/html` del contenedor. El contenido del archivo será:

```html
<html>

<body>

    <h2>Hello World!</h2>

</body>

</html>
```

- Además, actualiza el SO e instala el editor de texto Nano.
![CAP1](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio1_Docker2/Imagen%20pegada.png)
- Construye la imagen con `docker build` y asígnale el nombre `smr_apache`, mapeando el puerto `8087` local al puerto `80` del contenedor.
![CAP2](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio1_Docker2/Imagen%20pegada%20(2).png)

- Ejecuta un contenedor basado en la imagen creada y verifica que puedes ver la web en el navegador al acceder al puerto `8087`.
![CAP3](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio1_Docker2/Imagen%20pegada%20(3).png)
![CAP4](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio1_Docker2/Imagen%20pegada%20(4).png)

- Entra dentro del contenedor y comprueba que puedes editar el archivo `index.html` con Nano.
![CAP5](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio1_Docker2/Imagen%20pegada%20(5).png)

---

### Ejercicio 2

- Crea una imagen basada en MySQL con `smr` como password de root. Construye la imagen con el nombre `smr_mysql`.
![CAP6](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio2_Docker2/Imagen%20pegada.png)

- Crea otra imagen basada en phpMyAdmin. Añade como parámetros:

    - `PMA_ARBITRARY=1`
    - `UPLOAD_LIMIT=64`
  
![CAP7](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio2_Docker2/Imagen%20pegada%20(2).png)

- Construye esta segunda imagen con el nombre `smr_phpmyadmin`.
![CAP8](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio2_Docker2/Imagen%20pegada%20(3).png)

- Crea una red Docker llamada `smr_red`.

![CAP9](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio2_Docker2/Imagen%20pegada%20(4).png)

- Construye dos contenedores basados en las imágenes anteriores y conéctalos a la red recién creada. Los nombres serán `mysql_server` y `phpmyadmin`. Además, el contenedor phpMyAdmin mapeará el puerto local `22322` al `80` del contenedor.
![CAP10](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio2_Docker2/Imagen%20pegada%20(5).png)

- Abre tu navegador y accede a [http://ip_maquina_virtual:22322](http://ip_maquina_virtual:22322). Comprueba que se carga la página de login de phpMyAdmin y que puedes acceder a ella (el nombre del servidor será el del contenedor de MySQL).
![CAP11](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio2_Docker2/Imagen%20pegada%20(6).png)

- Inspecciona la red y comprueba que ambos contenedores están conectados a la misma.
![CAP12](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio2_Docker2/Imagen%20pegada%20(7).png)

---

### Ejercicio 3

- Modifica el ejercicio anterior para hacer todo con Docker Compose.

- Crea un volumen para persistir los datos de MySQL.

![CAP13](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio3_Docker2/Imagen%20pegada.png)
![CAP14](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio3_Docker2/Imagen%20pegada%20(2).png)
![CAP15](https://github.com/Ismail-wq2/Docker-II/blob/main/Ejercicio3_Docker2/Imagen%20pegada%20(3).png)
