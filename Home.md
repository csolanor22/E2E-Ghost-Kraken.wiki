# Pros - Contras: Herramientas para pruebas de Regresión visual - VRT
## Resemble.js
Se escogió la herramienta Resemblejs para las pruebas de regresión visual

**Pros:**
* El algoritmo detrás de la herramienta que permite la comparación de imágenes, es una herramienta poderosa que puede dar información importante sobre las diferenicias.
* Se adaptan a diferentes herramientas de pruebas E2E (por ejemplo Playright o Cypress), no depende de una en específico.
* Se pueden resaltar fácilmente las diferencias, usando un color específico, para identificar los errores o cambios.
* La implementación es sencilla.
* La curva de aprendizaje de la herramienta es corta.

**Contras:**
* Es necesaria intervención humana para definir si lo que se reporta como un regrasión realmente lo es.
* Es difícil definir de entrada cuál puede ser un porcentaje de aceptación adecuado.
* Se deben tener textos específicos en las capturas de pantalla, que no difieran de la imagen de referencia con la de comparación, para que no genere falsos negativos.

***

# Pros - Contras: Herramientas de Pruebas E2E

## Kraken
Pros:
* Manejo intuitivo y usa herramientas ya conocidas y populares en la comunidad como cucumber.
* Uso de carpetas intuitivo y organizado
* Pruebas E2E web y mobile en una sola aplicación
* Reporte llamativo visualmente y de fácil lectura.

Contras:
* De difícil instalación debido a la compatibilidad con Node (Se debe indicar con que versión de Node se ejecuta de mejor manera).
* Necesita de otras instalaciones para su funcionamiento
* Ejecuta las pruebas de forma paralela esto ahorra tiempo pero consume muchos recursos de la máquina
* Los tiempos de pintado de la página cambian cuando se ejecutan varias pruebas en paralelo, esto hace que algunas pruebas fallen.
* Es difícil programar el orden en que se requieren correr las pruebas.

***

## Cypress
Pros: 
* Fácil instalación y configuración
* Permite ser ejecutado visualizando los pasos en el navegador o desatendido
* Se encuentra mucha documentación que permite generar los scripts de ejecución de pruebas
* Documenta los hallazgos, con imágenes y videos

Contras:
* Requiere conocimiento de la sintaxis para realizar los scripts
* Requiere buenos recursos de máquina para realizar las pruebas.
* Solo emplea Chrome como navegador para pruebas, lo que limita la validación en otros browsers

