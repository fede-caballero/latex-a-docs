# LaTeX a Google Docs Premium ✨

Una herramienta web súper ligera y rápida (en un solo archivo HTML) para convertir expresiones matemáticas de LaTeX directamente en texto enriquecido que puede pegarse perfectamente en Google Docs, Microsoft Word u otros procesadores de texto, sin necesidad de instalar extensiones.

## 🚀 Características

- **Sin dependencias ni instalaciones:** Es solo un archivo `index.html`. Ábrelo en cualquier navegador web y listo. Funciona 100% offline.
- **Tipografía Nativa Perfecta:** A diferencia de otras herramientas que pegan imágenes o caracteres Unicode incompatibles, esta herramienta utiliza etiquetas HTML (`<sub>`, `<sup>`) y formatea la salida para que se pegue directamente en **Calibri tamaño 14 y color negro** (ideal para normativas académicas).
- **Cursiva Matemática:** Transforma automáticamente las variables (letras A-Z) en sus equivalentes tipográficos de cursiva matemática (ej. `x` ➜ `𝑥`, `L` ➜ `𝐿`), logrando que las ecuaciones parezcan nativas.
- **Protección Inteligente:** Detecta comandos comunes (`\sin`, `\max`, `\min`, `\text{}`, `CSI`, `dBZ`) y evita pasarlos a cursiva, respetando las reglas de escritura matemática.
- **Acentos Matemáticos y Símbolos:** Soporta acentos como `\hat{Y}` (Ŷ), `\vec{}`, `\bar{}`, `\tilde{}` y conversión automática de letras griegas (`\alpha` ➜ `α`) y símbolos de conjuntos (`\in`, `\cup`, `\ldots`, etc.).
- **Historial Integrado:** Guarda automáticamente las últimas 10 conversiones para que puedas reutilizar fórmulas rápidamente a lo largo de tu redacción.

## 🛠️ Cómo usarlo

1. Descarga o clona este repositorio.
2. Haz doble clic en el archivo `index.html` para abrirlo en tu navegador.
3. Escribe tu expresión de LaTeX (por ejemplo: `$L_{in} + L_{out}$` o `\hat{Y}_k`).
4. Haz clic en el botón **"📋 Copiar Fórmula Mágica"**.
5. Ve a Google Docs y presiona `Ctrl + V` (o Pegar). ¡La fórmula aparecerá perfectamente formateada!

## 🌐 Hosting en GitHub Pages

Dado que es un archivo estático, puedes alojar esta herramienta gratis usando **GitHub Pages**:
1. Sube este repositorio a tu cuenta de GitHub.
2. Ve a los ajustes del repositorio (**Settings**).
3. En la barra lateral izquierda, haz clic en **Pages**.
4. En "Source", selecciona la rama `main` y guarda.
5. ¡Listo! En un par de minutos tendrás un enlace público para compartir la herramienta con tus compañeros de estudio o trabajo.

## 📄 Licencia

Este proyecto se distribuye bajo la licencia MIT. Eres libre de usarlo, modificarlo y compartirlo.
