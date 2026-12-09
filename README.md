# Valhalla - Landing Page

## Informacion del proyecto

- **Desarrollador:** Carlos Sehuanes
- **Clan:** Tesla
- **Cohorte:** 8

## Descripcion

Valhalla es una landing page de una empresa dedicada a la auditoria de software, que ayuda a detectar errores, vulnerabilidades y riesgos antes de que lleguen a produccion.

El proyecto lo desarrolle utilizando HTML semantico y CSS, aplicando un enfoque mobile-first para adaptar la pagina a dispositivos moviles, tablets y computadores.

## Enlaces del proyecto

- **Repositorio de GitHub:** [Agregar enlace]
- **GitHub Pages:** [Agregar enlace]

## Tecnologias utilizadas

- HTML5
- CSS3
- Flexbox
- CSS Grid
- Media Queries
- Google Fonts
- Git
- GitHub

## Secciones de la pagina

- Header y menu de navegacion
- Hero
- About Us
- Services
- FAQ y Newsletter
- Testimonials
- Footer

## Decisiones tecnicas

### 1. HTML semantico y navegacion sin JavaScript

Utilice etiquetas semanticas como header, nav, main, section, article y footer para organizar mejor el contenido de la pagina, para que los lectores de pantalla sepa sobre que se esta haciendo la informacion (Por ejemplo que sepan que esto es de encabezado).

Para el menu movil y las preguntas frecuentes utilice las etiquetas details y summary, ya que permiten mostrar y ocultar contenido sin necesidad de utilizar JavaScript y me parecio mas optimo que utilizar label en input con checkbox.

### 2. Uso de Flexbox y CSS Grid

Utilice Flexbox para organizar los elementos del header, los formularios, las listas de servicios y el contenido de las secciones.

Utilice CSS Grid en las pantallas grandes para distribuir en dos columnas las secciones About Us, Services y FAQ.

### 3. Reutilizacion de estilos CSS

Cree clases reutilizables como section-container, section-content, section-tag, section-title y section-description porque varias secciones compartian los mismos estilos, con esto evite codigo repetido y facilitar el mantenimiento del proyecto. Tambien utilice variables CSS para los colores, espaciados, tipografia y bordes.

## Diseño responsive

El proyecto fue desarrollado con un enfoque mobile-first. Primero realice el diseño para dispositivos moviles y despues utilice media queries para adaptar el contenido a pantallas mas grandes.

| Dispositivo | Resolucion |
| --- | --- |
| Mobile | Desde 320px |
| Tablet | Desde 768px |
| Desktop | Desde 1024px |

## Funcionalidades sin JavaScript

- Menu movil mediante details y summary.
- Preguntas frecuentes desplegables.
- Carrusel de testimonios mediante Flexbox, scroll-snap y enlaces internos.
- Validacion nativa de correo electronico mediante HTML y CSS.
- Navegacion entre las secciones mediante identificadores.

Los formularios realizan una validacion del correo electronico, pero no almacenan informacion porque el proyecto no cuenta con backend.

## Retos encontrados y soluciones

| Reto | Solucion |
| --- | --- |
| Crear el menu movil sin JavaScript | Utilice details y summary. |
| Evitar que el logo cambiara de posicion al abrir el menu | Utilice align-items: flex-start. |
| Crear el degradado con lineas diagonales | Combine radial-gradient y repeating-linear-gradient. |
| Evitar la repeticion de estilos | Cree clases reutilizables y variables CSS. |
| Crear un carrusel sin JavaScript | Utilice Flexbox, overflow-x y scroll-snap. |
| Adaptar las secciones a diferentes pantallas | Utilice media queries y CSS Grid. |



## Uso de inteligencia artificial

Durante el desarrollo del proyecto utilice ChatGPT como herramienta de apoyo para consultar dudas sobre HTML y CSS, comprender propiedades, revisar fragmentos de codigo, resolver errores y recibir orientacion para la implementacion de las secciones.

## Recursos utilizados

- Google Fonts - Inter
- Fotografias de referencia para la seccion About Us y los testimonios
- Iconos SVG

## Capturas del proyecto

### Version mobile - 375px

![Version mobile](./assets/img/mobile.png)

### Version desktop - 1440px

![Version desktop](./assets/img/desktop.png)

### Validacion W3C

![Validacion W3C](./assets/img/validation.png)

## Sitios publicados


- [Repositorio de GitHub](https://github.com/sehuanesesteban76-netizen/valhalla-landing--Carlos-Esteban-Sehuanes-Leon-)

- [GitHub Pages - Valhalla Landing Page](https://sehuanesesteban76-netizen.github.io/valhalla-landing--Carlos-Esteban-Sehuanes-Leon-/)