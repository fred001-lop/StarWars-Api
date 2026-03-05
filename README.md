# ⭐ StarWars API (Java)

Proyecto simple en **Java** que consume una API pública de Star Wars para obtener información sobre películas.

## 📌 Descripción

Este proyecto demuestra cómo consumir una **API REST externa usando Java**.
La aplicación obtiene información sobre las películas de Star Wars desde el siguiente endpoint:

https://swapi.info/api/films

El programa procesa la respuesta en formato JSON y muestra información de las películas como:

* Título
* Director
* Fecha de lanzamiento
* Episodio

Este proyecto fue creado con fines de **aprendizaje y práctica en el consumo de APIs** usando Java.

---

## 🚀 Tecnologías utilizadas

* Java
* HTTP Client
* Consumo de APIs REST
* Manejo de datos JSON

---

## 🌐 API externa utilizada

Este proyecto utiliza **SWAPI (Star Wars API)**, una API pública que proporciona datos del universo de Star Wars, incluyendo:

* Películas
* Personajes
* Planetas
* Naves espaciales

Endpoint utilizado en este proyecto:

https://swapi.info/api/films

---

## 📂 Estructura del proyecto

```
src
 ├── model
 │   └── Film.java
 ├── service
 │   └── ApiService.java
 └── Main.java
```

* **model** → Representa los datos de las películas
* **service** → Maneja las peticiones a la API externa
* **Main** → Ejecuta la aplicación

---

## ▶️ Cómo ejecutar el proyecto

1. Clonar el repositorio

```
git clone https://github.com/fred001-lop/StarWars-Api.git
```

2. Entrar a la carpeta del proyecto

```
cd StarWars-Api
```

3. Compilar y ejecutar

```
javac Main.java
java Main
```

---

## 📖 Ejemplo de datos obtenidos

Ejemplo de información de una película:

```
Título: A New Hope
Director: George Lucas
Fecha de lanzamiento: 1977-05-25
Episodio: IV
```

---

## 🛠 Posibles mejoras

* Filtrar películas por episodio
* Mostrar personajes de cada película
* Mejorar el manejo de errores
* Crear endpoints propios para una API REST
* Agregar pruebas unitarias

---

## 👨‍💻 Autor

Desarrollado por **Fredy Lopez** como proyecto de práctica para aprender consumo de APIs en Java.

⭐ *Que la fuerza te acompañe.*
