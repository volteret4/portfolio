# portfolio

Primera versión del portfolio personal, hecha con Hugo y el tema hugo-profile. La actual está en [about](https://github.com/volteret4/about).

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/portfolio/)

## Instalación

Necesitas [Hugo](https://gohugo.io/) en su edición extendida. El tema es un submódulo.

```bash
git clone --recurse-submodules https://github.com/volteret4/portfolio.git && cd portfolio
```

```bash
hugo server
```

Se abre en <http://localhost:1313> (con la ruta que tenga `baseURL`).

## Uso

**Versión pública:** <https://volteret4.github.io/portfolio/>.

La configuración está en `hugo.yaml`. GitHub Pages sirve la carpeta `docs/`, así que hay que regenerarla antes de subir:

```bash
hugo
```
