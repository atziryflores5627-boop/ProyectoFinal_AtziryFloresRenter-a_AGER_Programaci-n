# AGER — Tu huerto de confianza

Prototipo web interactivo diseñado como guía práctica de agricultura urbana y cultivo doméstico. Su objetivo es facilitar el inicio y mantenimiento de un huerto en casa mediante fichas técnicas claras, filtros de dificultad y alternativas ecológicas de cuidado.

---

## Características incluidas (Fase 1 - Prototipo)

* **Página de Bienvenida (`index.html`):** Vista principal a pantalla completa con identidad de marca y acceso directo a la guía.
* **Catálogo Interactivo de Cultivos (`guia.html`):** 8 fichas técnicas de especies (jitomate, chile, cilantro, epazote, cebollín, calabacita, hierbabuena y frijol) con requerimientos de luz, profundidad de maceta, tiempos de cosecha y consejos prácticos.
* **Filtrado Dinámico:** Clasificación en tiempo real de los cultivos según su nivel de dificultad (*Todas*, *Muy fácil*, *Fácil* y *Media*).
* **Guía de Fertilizantes y Control de Plagas Caseros:** 4 preparaciones orgánicas detalladas por ingredientes, preparación y frecuencia de uso.
* **Directorio de Insumos:** Recomendaciones de sustratos, abonos, herramientas y materiales reciclables.
* **Diseño Responsivo:** Interfaz adaptable a dispositivos móviles y escritorio.

---

## Tecnologías utilizadas

* **HTML5:** Estructura semántica del contenido.
* **Tailwind CSS (vía CDN):** Maquetación, sistema de rejillas (*Grid/Flexbox*) y diseño responsivo.
* **JavaScript (Vanilla):** Lógica del filtro interactivo por dificultad y estados activos de interfaz.

---

## Estructura del proyecto

```text
├── index.html      # Página de inicio / bienvenida
├── guia.html       # Guía principal, catálogo filtrable, fertilizantes y productos
└── README.md       # Documentación del repositorio