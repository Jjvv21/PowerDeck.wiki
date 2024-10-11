# 1. Estructura de Branches
Para mantener el proyecto organizado y asegurar un desarrollo fluido, utilizaremos una estrategia de Git Flow con los siguientes branches principales:
* main: Este branch contiene el código listo para producción y siempre debe estar estable. Ningún desarrollador debe hacer commits directos en main.
* develop: Es el branch donde se integra el código de todas las funcionalidades que están en desarrollo. Aquí es donde se hará el merge de los feature branches tras pasar las revisiones.
# 2. Creación y uso de Branches
* Feature Branches: Cada nueva funcionalidad o tarea debe desarrollarse en un branch individual que parta de develop. El nombre de estos branches debe seguir la convención: feature/[nombre-de-la-funcionalidad].
* Cuándo crear un Feature Branch: Cada vez que un miembro del equipo empiece a trabajar en una nueva funcionalidad o corrección.
* Reglas para Feature Branches: Deben mantenerse pequeños y con un propósito claro para facilitar las revisiones.

## Ejemplo de creación de un branch de funcionalidad:
`git checkout develop`
`git pull origin develop`
`git checkout -b feature/crear-baraja`

# 3. Proceso de Merge
Una vez que el desarrollo en el feature branch está completo y probado:
*  Abrir un Pull Request (PR): El código debe ser revisado por al menos un miembro del equipo antes de hacer un merge a develop. El PR debe incluir detalles claros de lo que implementa y los pasos para verificarlo.
* Revisiones de Código: El equipo debe seguir los estándares definidos (ver más abajo) y cada cambio debe ser aprobado por un revisor antes de hacer el merge.

*  Merge a develop: Una vez aprobados los cambios, se puede realizar el merge en develop. Se recomienda hacer squash commits para mantener un historial limpio.
* Ejemplo de cómo hacer un merge a develop:
`git checkout develop`
`git pull origin develop`
`git merge --squash feature/crear-baraja`
# 4. Revisiones de Código y Aprobaciones de PR
* Revisiones de Código: Todos los PR deben ser revisados por al menos un revisor. Se recomienda utilizar las siguientes pautas durante la revisión:
* * Verificar que el código cumpla con los estándares de programación del equipo.
* * Asegurarse de que las pruebas asociadas pasen correctamente.
* * Revisar que el código esté correctamente documentado, si es necesario.
* * Comprobar que los cambios están correctamente aislados en el branch de la funcionalidad.
* Aprobación del PR: Un PR puede ser aprobado si cumple con los siguientes criterios:
* * Todo el código ha sido revisado por otro miembro del equipo.
* * Las pruebas automatizadas pasan sin errores.
* * Los comentarios de revisión han sido abordados (si los hubo).
# 5. Estrategia de Branches para el Sprint 1
Para el Sprint 1, los siguientes branches serán creados:
* `main`:Código listo para producción.
* `develop`: Código en desarrollo.
* `feature/crear-baraja:` Ejemplo de branch para desarrollar la funcionalidad de creación de una baraja.
Cada feature branch debe crearse desde develop y al finalizar, debe hacer merge a develop a través de un PR con revisión.

# Estándares de Programación del Equipo
1. Convención de Nombres:
* Clases: `PascalCase` 
* Métodos y variables:`camelCase`
* Constantes: `UPPER_SNAKE_CASE`
2. Formato del Código:
* Mantener el código bien documentado, especialmente las funciones complejas.
* Limitar las líneas de código a 80 caracteres siempre que sea posible.
* Separar las responsabilidades en métodos claros y concisos.
