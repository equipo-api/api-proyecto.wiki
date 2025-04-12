¿Cómo integrarse al proyecto?

Haz fork o pide acceso a la organización en GitHub.

Clona el repositorio:

git clone https://github.com/organizacion/api-proyecto.git
cd api-proyecto

Cambia a la rama de desarrollo:

git checkout develop

Crea una nueva rama feature:

git checkout -b feature/nombre-de-tu-funcionalidad

Crea tu funcionalidad (por ejemplo, consumir una API con HTML/JS).

Haz add, commit y push:

git add .
git commit -m "feat: agregar funcionalidad X"
git push origin feature/nombre-de-tu-funcionalidad

🔁 Cómo hacer un Pull Request (PR)

Ve a GitHub y crea un Pull Request desde tu rama feature/* hacia develop.

Agrega título y descripción.

Espera aprobación de otro miembro del equipo.

Si el PR no se puede mergear directamente, probablemente:

Falta la aprobación de otro miembro.

Hay conflictos que debes resolver.

✅ Cómo aprobar un Pull Request

(Solo para miembros del equipo autorizados)

Entra al PR en GitHub.

Haz clic en Review changes > Approve.

Luego el autor podrá hacer clic en Merge Pull Request.

Ejemplo: consumir PokeAPI

Crear rama:

git checkout -b feature/consumir-pokeapi

Commit y push:

   git add index.html
   git commit -m "feat: consumir pokeapi y mostrar imagen del pokemon"
   git push origin feature/consumir-pokeapi

Crear PR → feature/consumir-pokeapi → develop

Esperar revisión o aprobar si tienes permisos.

🧠 Recuerda: no se debe trabajar directo sobre main. Usa develop y ramas feature/*, release/* y hotfix/* según el caso.


