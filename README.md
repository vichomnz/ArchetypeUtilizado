# Guía para crear y usar el Archetype Grupo Cordillera

Este proyecto sirve como base para generar un **Maven Archetype** (plantilla de proyecto) que permitirá estandarizar la creación de nuevos microservicios basados en Quarkus dentro de la organización.

## Paso 1: Generar el Archetype desde el proyecto base

Para crear el archetype basado en este proyecto, ejecuta el siguiente comando dentro de la carpeta `ArchetypeGrupoCordillera`:

```bash
cd ArchetypeGrupoCordillera
./mvnw archetype:create-from-project
```

Este comando creará el archetype en `target/generated-sources/archetype/`.

## Paso 2: Instalar el Archetype localmente

Para poder usar el archetype, debes instalarlo en tu repositorio local de Maven:

```bash
cd target/generated-sources/archetype/
./mvnw install
```

## Paso 3: Usar el Archetype para crear un nuevo proyecto

Una vez instalado, puedes generar un nuevo proyecto basado en esta plantilla utilizando el siguiente comando desde cualquier directorio:

```bash
mvn archetype:generate \
  -DarchetypeGroupId=com.grupocordillera \
  -DarchetypeArtifactId=ArchetypeGrupoCordillera-archetype \
  -DarchetypeVersion=1.0-SNAPSHOT \
  -DgroupId=tu.nuevo.grupo \
  -DartifactId=nombre-de-tu-proyecto \
  -Dversion=1.0.0-SNAPSHOT \
  -DinteractiveMode=false
```

### Parámetros a personalizar:
- `DgroupId`: El groupId de tu nuevo proyecto (ej. `com.empresa.servicio`).
- `DartifactId`: El nombre de tu nuevo proyecto.
- `Dversion`: La versión inicial de tu proyecto.
