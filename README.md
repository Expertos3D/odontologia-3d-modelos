# odontologia-3d-modelos

Archivos que usa el generador de dientes 3D de EXPERTOS3D (https://expertos3d.com/aplicaciones/odontologia-3d).

- `31.stl` … `48.stl`: 16 dientes inferiores (numeración FDI), sin cambios respecto al original.
- `mandibula.stl`: mandíbula sin la peana de estabilización y simplificada (tolerancia 0,1 mm, unos 50 000 triángulos).
- `conjunto-1.bin`: los 17 modelos anteriores en un solo archivo compacto (deflate-raw), con los mismos triángulos y coordenadas redondeadas a 0,001 mm; sin las motas sueltas del escaneo de la mandíbula. Es el que carga el generador; los STL sueltos quedan como reserva.

Fuente: Kızılay Ö. C., Pektaş M. Y., «3D-printable mandibular and individual tooth models for a reusable, low-cost tooth extraction simulator», Zenodo, 2026, https://doi.org/10.5281/zenodo.25185011.
Licencia: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Cambios de EXPERTOS3D: peana retirada y mandíbula simplificada.
En el original la mandíbula está ampliada un 10 % respecto a los dientes para dejar sitio a una capa de silicona. Uso educativo; no apto para uso clínico.
