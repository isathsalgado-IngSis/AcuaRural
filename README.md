# AcuaRural

## 1. Descripción del proyecto

**AcuaRural** es una aplicación de escritorio desarrollada en Java que permite gestionar y llevar un seguimiento de los muestreos sanitarios relacionados con el control y monitoreo del agua en las comunidades rurales.

El sistema cuenta con dos tipos de usuarios: el coordinador sanitario y los fontaneros. Cada uno dispone de un espacio con diferentes opciones para administrar su información y realizar las actividades correspondientes a su función.

La aplicación busca facilitar el registro, consulta y seguimiento de los muestreos sanitarios, además de llevar un control de los puntos obtenidos por los fontaneros.

## 2. Objetivo

Desarrollar un sistema informático que facilite la gestión de los muestreos sanitarios del agua en comunidades rurales, permitiendo registrar las actividades realizadas por los fontaneros, consultar la información almacenada y llevar un seguimiento de los resultados mediante un sistema de puntos y un ranking.

También busca organizar la información de los usuarios y ofrecer herramientas que faciliten la supervisión por parte del coordinador sanitario.

## 3. Funcionalidades

### Para el coordinador sanitario
- Registro e inicio de sesión.
- Consulta y actualización de sus datos personales.
- Modificación de contraseña.
- Visualización de la cantidad de fontaneros registrados.
- Consulta de las veredas monitoreadas.
- Visualización del total de muestreos realizados.
- Consulta de los muestreos organizados por categoría.
- Consulta de los registros de los fontaneros.
- Filtrado de muestreos por fontanero.
- Visualización del ranking de fontaneros según sus puntos sanitarios.

### Para el fontanero
- Registro e inicio de sesión.
- Consulta y actualización de sus datos personales.
- Modificación de contraseña.
- Registro de muestreos sanitarios.
- Consulta de sus muestreos y de los registros disponibles.
- Búsqueda de muestreos por identificador y categoría.
- Modificación de la categoría de un muestreo.
- Eliminación de sus propios muestreos.
- Consulta de sus puntos sanitarios acumulados.
- Visualización de su posición y progreso dentro del sistema.

### Gestión de muestreos
El sistema maneja cuatro categorías de actividades:

1. Medición de cloro residual libre y pH en tanque.
2. Prueba de turbiedad y muestra microbiológica.
3. Lavado, desinfección y purga de tanques comunitarios.
4. Reparación de fugas en tubería principal de aducción.

Cada muestreo cuenta con un identificador, fecha y hora, categoría, fontanero responsable y puntos otorgados.

## 4. Tecnologías utilizadas

- **Java:** lenguaje de programación utilizado para desarrollar la lógica y el funcionamiento de la aplicación.
- **Java Swing:** biblioteca utilizada para construir las interfaces gráficas y los componentes visuales.
- **NetBeans IDE:** entorno de desarrollo utilizado para programar, diseñar y ejecutar el proyecto.
- **Persistencia mediante serialización:** almacenamiento de la información en archivos `.dat`, utilizando flujos de entrada y salida de objetos.
- **Programación orientada a objetos:** organización del código mediante clases, objetos, atributos, métodos, herencia y encapsulamiento.
- **Ant:** herramienta de construcción utilizada por el proyecto para compilar y ejecutar la aplicación.

## 5. Estructura del proyecto

El proyecto está organizado en los siguientes paquetes:

```text
AcuaRural/
│
├── src/
│   ├── acuarural/
│   │   ├── AcuaRural.java
│   │   │
│   │   ├── Logica/
│   │   │   ├── Persona.java
│   │   │   ├── Coordinador.java
│   │   │   ├── Fontanero.java
│   │   │   ├── MuestreoSanitario.java
│   │   │   ├── ServicioCoordinador.java
│   │   │   ├── ServicioFontanero.java
│   │   │   └── ServicioMuestreoSanitario.java
│   │   │
│   │   ├── Persistencia/
│   │   │   └── GenericDAO.java
│   │   │
│   │   └── Presentacion/
│   │       ├── FramePrincipal.java
│   │       ├── FrameCoordinador.java
│   │       ├── FrameFontanero.java
│   │       ├── FrameResgistrase.java
│   │       ├── FrameModificarContrasenaC.java
│   │       ├── FrameModificarContrasenaF.java
│   │       └── PanelFondo.java
│   │
│   └── Recursos/
│       ├── iconos/
│       └── imagenes/
│
├── nbproject/
├── test/
├── build.xml
└── manifest.mf
```

**Organización de los paquetes:**
Logica: contiene las clases principales del sistema, los modelos de datos y los servicios encargados de ejecutar las operaciones y reglas del negocio.

Persistencia: contiene la clase GenericDAO, encargada de guardar, consultar, actualizar y eliminar objetos mediante archivos.

Presentacion: contiene las ventanas y componentes gráficos con los que interactúan el coordinador y los fontaneros.

Recursos: almacena las imágenes e iconos utilizados en las interfaces.

AcuaRural.java: contiene el método principal que inicia la aplicación.

6. Cómo ejecutarlo

Para ejecutar el proyecto se recomienda utilizar Apache NetBeans IDE.

Descargar o clonar el repositorio de AcuaRural desde GitHub.

Descomprimir el proyecto si se descargó como archivo ZIP.

Abrir Apache NetBeans.

Seleccionar File (Archivo) → Open Project (Abrir proyecto).

Buscar y seleccionar la carpeta principal AcuaRural.

Esperar a que NetBeans reconozca y cargue el proyecto.

Verificar que se encuentre instalado un JDK compatible con la versión de Java configurada en el proyecto.

Ejecutar el proyecto utilizando la opción Run Project (Ejecutar proyecto).

La clase principal de ejecución es:

acuarural.AcuaRural

Al iniciar, se mostrará la ventana principal, desde donde se podrá acceder al sistema como coordinador o fontanero.

Nota: La aplicación almacena la información mediante archivos .dat, por lo que estos se generan localmente durante el uso del sistema.
