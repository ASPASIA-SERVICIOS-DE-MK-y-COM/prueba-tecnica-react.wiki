# Abstract

Ambito | Recomendación | Obs.
-- | -- | --
Plataforma | AWS | Se consideran dos entornos: Desarrollo y Producción
Entorno | Kubernetes y Docker | Se gestionarán contenedores por medio de Kubernets para facilitar los despliegues y la movilidad entre entornos y de ser necesario, entre proveedores
Entorno | Serverless | Algunas apps o funcionalidades que no requieran gestionar persistencia, se elaborarán en entornos servlerless
Stack | MERN | MongoDB, Express.js, React.js y Node.js
Complementos | MySQL | Persistencia de datos relacionales
Complementos | Nest.js | Framework Backend complemento para Express.js y Node.js

# BackEnd

Vamos a aplicar el **patron hexagonal** en nuestro proyecto. Este patrón aísla por capas el dominio de la comunicación con los otros actores (frontend y orígenes de datos). En este contexto, utilizaremos la siguiente estructura de carpetas:

```src
— modules
    |— [module] # (atiende al concepto del modulo)
        |— application
            |— controller
            |— dto
        |— domain
            |— entities 
            |— incomming
            |— model
            |— outgoing
            |— services
        |— infra
            |— database
            [module].module.ts
    - shared
        |- domain
        |- infra

```

Entonces, las carpetas tienen los siguientes objetivos:

* `modules\[module]` corresponde al modulo funcional del negocio, por ejemplo, marketing, usuarios, empresas, geo, proyectos, etc.
* `modules\[module]\application\controller` controladores y los endpoints que implementan.
* `modules\[module]\application\dto` Todos los dto con los que se interactúa con el exterior.
* `modules\[module]\domain\entities` Clases tipo entity que referencian a tablas en la base de datos relacional.
* `modules\[module]\domain\incomming` Tipos e interfaces relacionados con los repositorios los que se encargan de traer datos de un servicio web, de una base de datos o de un archivo.
* `modules\[module]\domain\services` Un servicio es responsable de interactuar con los modelos y realizar acciones en ellos. Por ejemplo, para obtener las solicitudes de campaña o darles curso.
* `modules\[module]\infra\dto` Todos los dto que recibimos de un repositorio.
* `modules\[module]\infra\instances` Hemos creado instancias concretas para nuestros clientes y repositorios. Puedes ver como el punto de entrada de tu sistema.
* `modules\[module]\infra\repositories` Aquí se definen los repositorios que necesitamos para obtener los datos de los servicios (implementan las interfaces de `\domain\repositories`, y utilizan los dto´s de `\infra\dto`.
* `modules\[module]\infra\components\views\components` Componentes gráficos que interactúan con nuestros modelos y servicios.

# Arquitectura FrontEnd

Vamos a aplicar el **patron hexagonal** en nuestro proyecto. Este patrón aísla por capas el dominio de la comunicación con los otros actores (usuario y backend). En este contexto, utilizaremos la siguiente estructura de carpetas:

```src
— assets 
— lib 
— [module] # atiende al concepto del modulo
    |— domain
        |— models 
        |— repos
        |— services
    |— infra
        |— dto
        |— instances
        |— repos
        |— views
            |— components

```

Entonces, las carpetas tienen los siguientes objetivos:

* `assets`: recursos estáticos como fuentes, imágenes, videos, etc.
* `lib`: funciones que no están dentro de dominio o infraestructura
* `[module]` corresponde al modulo funcional del negocio, por ejemplo, marketing, usuarios, empresas, geo, proyectos, etc.
* `[module]\domain\models`: Aquí tenemos los modelos que necesitemos, tanto tipos como interfaces de cada modelo que serán implementadas en infra.
* `[module]\domain\repositories`: Tipos e interfaces relacionados con los repositorios los que se encargan de traer datos de un servicio web, de una base de datos o de un archivo.
* `[module]\domain\services`: Un servicio es responsable de interactuar con los modelos y realizar acciones en ellos. Por ejemplo, para obtener las solicitudes de campaña o darles curso.
* `[module]\infra\dto`: Todos los dto que recibimos de un repositorio.
* `[module]\infra\instances`: Hemos creado instancias concretas para nuestros clientes y repositorios. Puedes ver como el punto de entrada de tu sistema.
* `[module]\infra\repos`: Aquí se definen los repositorios que necesitamos para obtener los datos de los servicios (implementan las interfaces de \domain\repos, y utilizan los dto´s de \infra\dto.
* `[module]\infra\views\components`: Componentes gráficos que interactúan con nuestros modelos y servicios.