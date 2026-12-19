# 📚 Biblioteca UCR · Recinto de Grecia

**Sistema de gestión de biblioteca con escritorio en Tkinter, construido sobre estructuras de datos implementadas desde cero:** árbol AVL, árbol rojinegro y tabla hash con encadenamiento.

Sin librerías para la lógica central: el balanceo, las rotaciones, el hashing y la resolución de colisiones están escritos a mano y probados.

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter%20%2F%20ttk-2b5b84)
![uv](https://img.shields.io/badge/deps-uv-DE5FE9)
![License](https://img.shields.io/badge/license-Apache--2.0-blue)

<p align="center">
  <img src="docs/img/tab_libros.png" alt="Pestaña de libros: catálogo listado en inorden desde el árbol AVL" width="760">
</p>

<table>
  <tr>
    <td><img src="docs/img/tab_estudiantes.png" alt="Pestaña de estudiantes (tabla hash)"></td>
    <td><img src="docs/img/tab_prestamos.png" alt="Pestaña de préstamos (árbol rojinegro)"></td>
  </tr>
  <tr>
    <td align="center"><sub>Estudiantes · tabla hash</sub></td>
    <td align="center"><sub>Préstamos · árbol rojinegro</sub></td>
  </tr>
</table>

---

## Qué hace

- **Catálogo de libros:** alta, búsqueda por código, título o autor, listado ordenado y eliminación.
- **Registro de estudiantes:** alta, búsqueda por carnet, nombre o carrera y eliminación.
- **Préstamos y devoluciones:** préstamos a 15 días con fecha de vencimiento calculada; un libro prestado no se puede volver a prestar.
- **Integridad de datos:** no se puede borrar un libro que está prestado ni un estudiante con préstamos pendientes.
- **Persistencia:** todo se guarda en archivos planos y se recarga al abrir la aplicación.

## Por qué cada estructura

| Entidad | Estructura | Clave | Por qué |
| :--- | :--- | :--- | :--- |
| Libros | **Árbol AVL** | Código del libro | Búsqueda, inserción y eliminación en O(log n) y recorrido inorden ya ordenado para el catálogo. |
| Estudiantes | **Tabla hash** con listas enlazadas | Carnet | Acceso promedio O(1) por carnet; las colisiones se resuelven por encadenamiento. |
| Préstamos | **Árbol rojinegro** | Código de préstamo | Balanceo con menos rotaciones que el AVL en un conjunto que cambia mucho (préstamos y devoluciones). |

Las búsquedas por campos que no son la clave (autor, título, nombre, carrera) recorren la estructura completa, en O(n).

## Ejecutar

Requiere Python 3.12+ y [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/FerretoDev/biblioteca-ucr-grecia.git
cd biblioteca-ucr-grecia
uv sync
uv run main.py
```

Pruebas:

```bash
uv run pytest test                          # tabla hash
uv run python test/test_arbol_rojinegro.py  # propiedades del árbol rojinegro
uv run python test/test_sistema_prestamos.py
```

> Las pruebas de préstamos escriben en `datos/`. Si querés conservar los datos de ejemplo, restauralos con `git checkout -- datos/`.

## Estructura

```text
estructura_datos/
├── arbol_avl/           # inserción, 4 rotaciones, eliminación, búsquedas
├── arbol_rojinegro/     # inserción con recoloreo, eliminación con reparación
└── tabla_hash/          # función hash + listas enlazadas para colisiones
clases/                  # Libro, Estudiante, Prestamo
gui/
├── interfaz.py          # interfaz Tkinter/ttk
├── sistema_prestamos.py # reglas de negocio de préstamos
├── gestor_eliminacion.py# validaciones antes de borrar
└── xml_manager.py       # lectura y escritura de datos
datos/                   # libros, estudiantes y préstamos de ejemplo
docs/                    # informe técnico y guía de usuario (LaTeX → PDF)
```

### Formato de datos

Los archivos de `datos/` tienen extensión `.xml` (requisito del curso), pero son texto plano con campos separados por `%`:

```text
libros.xml       1001%Silvia Guardi%Estructuras de Datos%2006%MCGrawHill%Computación
estudiantes.xml  1001%Ana García%Informática%8888-1111%ana@ucr.ac.cr%Grecia
prestamos.xml    1000%1001%1001%2026-06-20
```

## Documentación

- [Informe técnico (PDF)](docs/informe/informe.pdf): diseño, problemas encontrados y conclusiones.
- [Guía de usuario (PDF)](<docs/guia de usuario/guia usuario.pdf>)

## Contexto

Proyecto programado del curso **Estructuras de Datos**, Universidad de Costa Rica, Sede de Occidente, Recinto de Grecia (I Ciclo 2026).

**Autores:** Marcos Ferreto Estrada ([@FerretoDev](https://github.com/FerretoDev)) · Paulo Anchía Correás
