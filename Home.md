**Wiki del Proyecto - Consumo y modificación de Pokeapi**

Modelo de ramas:
Este repositorio implementa el modeloGit Flow. Las ramas principales son:

- 'main': contiene el código en producción.
- 'develop': rama para integrar las funcionalidades antes de pasar a producción.
- 'feature': ramas que se crean para trabajar en nuevas funcionalidades (salen desde `develop`).
- 'release': se usan para preparar una nueva versión del proyecto.
- 'hotfix': se utilizan para solucionar errores urgentes directamente sobre `main`.

**Cómo integrarse al proyecto**
1. Solicita acceso a la organización.
2. Clona el repositorio:

   git clone https://github.com/organizacion/api-proyecto.git
   cd api-proyecto

3. Cambia a la rama 'develop':

   git checkout develop

4. Crea una nueva rama 'feature' para tu funcionalidad:

   git checkout -b feature/nombre-de-tu-funcionalidad

5. Realiza los cambios o agrega la funcionalidad.
6. Guarda los cambios, haz commit y súbelos:

   git add .
   git commit -m "feat: descripción de la funcionalidad"
   git push origin feature/nombre-de-tu-funcionalidad


**Cómo hacer un Pull Request**
1. En GitHub, crea un Pull Request desde tu rama 'feature' hacia 'develop'.
2. Agrega un título y una descripción clara.
3. Solicita revisión a otro colaborador del equipo.

> Nota: si no puedes hacer merge, puede que falte una revisión o haya conflictos que resolver.

### Aprobación de Pull Request
1. Un miembro del equipo debe ingresar al PR.
2. Desde la opción "Review changes", seleccionar "Approve".
3. Luego se podrá hacer el merge a 'develop'.



**Instrucciones para agregar nuevas funcionalidades**
1. Asegúrate de tener actualizada la rama 'develop':

   git checkout develop
   git pull origin develop
  
2. Crea una nueva rama 'feature':
  
   git checkout -b feature/nombre-funcionalidad
  
3. Agrega los cambios dentro del proyecto.
4. Guarda y haz commit:
  
   git add .
   git commit -m "feat: descripción de la funcionalidad"
  
5. Sube la rama a GitHub:
 
   git push origin feature/nombre-funcionalidad
 
6. Crea el Pull Request hacia 'develop'.
7. Espera revisión y aprobación.

No se debe trabajar directamente sobre 'main'. Todas las funcionalidades deben pasar primero por 'develop' y luego ser integradas mediante Pull Request.


