# Reconstrucción Semántica de Página Web  
**Taller de HTML Semántico**

Este proyecto consiste en reconstruir la estructura principal de la página inicial de **Super Mario Wiki (versión en español)** utilizando únicamente **HTML semántico**, sin CSS y sin copiar contenido literal.  
El objetivo es organizar el contenido de forma clara, accesible y semánticamente correcta, respetando las reglas del taller.

---

## 1. Página escogida
Elegí la página principal de **Super Mario Wiki (Fandom ES)** porque su estructura contiene:

- Un encabezado con bienvenida  
- Un menú de navegación  
- Secciones de contenido principales  
- Un artículo destacado  
- Noticias  
- Información secundaria  

Esto permite aplicar correctamente etiquetas semánticas como `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` y `<aside>`.

---

## 2. Cómo identifiqué cada parte semántica

Analicé visualmente la página y separé su contenido en bloques lógicos:

### ✔ Header
Incluye el título del sitio y un mensaje de bienvenida.  
Representa la identidad de la página.

### ✔ Nav
Contiene los enlaces principales del sitio, funcionando como navegación global.

### ✔ Main
Aloja todo el contenido principal. Dentro de él identifiqué:

- **Section: Contenido**  
  Con categorías como personajes, enemigos, juegos, objetos, etc.  
  Cada categoría se representó como un `<article>`.

- **Section: Super Mario Wiki es…**  
  Explicación general del sitio.

- **Section: Artículo destacado**  
  Presenta un personaje o elemento destacado.

- **Section: Noticias**  
  Varias noticias recientes, cada una en su propio `<article>`.

### ✔ Aside
Incluye información secundaria del proyecto (autoría).

### ✔ Footer
Contiene información legal y de cierre del documento.

---

## 3. Por qué usé cada etiqueta semántica importante

### **strong**
Para resaltar conceptos clave.

### **em**
Para enfatizar nombres o términos relevantes.

### **u**
Para destacar nombres de lugares importantes.

### **mark**
Para resaltar elementos icónicos.

### **blockquote**
Para incluir citas dentro del artículo destacado.

### **cite**
Para referenciar juegos o títulos mencionados.

### **abbr**
Para abreviar nombres de juegos largos.

### **time**
Para marcar fechas relevantes.

### **address**
Para incluir información del autor del proyecto.

Cada etiqueta fue usada **solo cuando el contenido lo justificaba**, no de forma artificial.

---

## 4. Qué partes decidí eliminar y por qué

La página original de Fandom incluye muchos elementos que **no forman parte del contenido real**, como:

- Publicidad  
- Banners de registro  
- Botones de redes sociales  
- Comentarios  
- Widgets interactivos  
- Elementos promocionales  
- Secciones automáticas de la plataforma  

Todos estos fueron eliminados porque:

- No aportan contenido informativo  
- No son parte del objetivo del taller  
- No deben incluirse según las instrucciones  
- No tienen valor semántico  
- No pertenecen a la estructura principal del sitio  

Solo reconstruí el **contenido real**, organizado de forma semántica y accesible.

---

## 📁 Estructura del repositorio

/index.html
/README.md


---

## ✔ Estado del proyecto
Reconstrucción completada utilizando únicamente HTML semántico, siguiendo las buenas prácticas de accesibilidad y estructura recomendadas.
