# Paint Win95 (Proyecto)

Descripción
-----------
Pequeña aplicación web tipo "Paint" con estilo Windows 95. Permite dibujar en el navegador usando herramientas básicas y utiliza recursos locales para cursores e iconos.

Características
---------------
- Interfaz inspirada en Windows 95.
- Herramientas de dibujo básicas (lápiz, borrador, colores, grosor de trazo).
- Recursos estáticos en carpetas `cursors/` e `icons/`.

Estructura del proyecto
-----------------------
- `index.html` — página principal y punto de entrada.
- `cursors/` — cursores personalizados usados por la UI.
- `icons/` — iconos y recursos gráficos.

Cómo usar
---------
1. Abrir `index.html` en un navegador moderno (Chrome, Edge, Firefox).
   - La forma más sencilla es hacer doble clic sobre `index.html` o arrastrarlo al navegador.
2. Si prefieres servirlo desde un servidor local (recomendado para evitar restricciones de origen):

PowerShell (desde la carpeta del proyecto):
```powershell
# Si tiene Python 3 instalado
python -m http.server 8000
# Luego abrir http://localhost:8000 en el navegador
```

Alternativa: usar la extensión "Live Server" de VS Code y pulsar "Go Live".

Notas técnicas
--------------
- Proyecto estático: no requiere backend ni instalación de dependencias para ejecución básica.

Contribuir
---------
Si quieres mejorar el proyecto:
- Abre un fork / rama y propon un pull request con mejoras (nuevas herramientas, optimizaciones, tests).
- Añade capturas o GIFs en la raíz (`screenshots/`) para documentar la UI si agregas funcionalidades visuales.

