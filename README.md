# Opciones de trabajo

Portal estático (un solo `index.html`) con ofertas de trabajo y pasantías en marketing y contenido audiovisual.

## Desplegar en Vercel
1. Crea un repositorio en GitHub y sube `index.html` y este `README.md`.
2. En vercel.com → **Add New → Project** → importa el repositorio.
3. Framework preset: **Other**. Sin build command. Deploy.

Para actualizar ofertas, edita el arreglo `jobs` dentro de `index.html` y haz push: Vercel redespliega solo.
