Especificación ([Development Container Specificacion](https://containers.dev/?utm_source=chatgpt.com)) que permite definir, configurar y ejecutar entornos de desarrollo utilizando contenedores.

> El entorno de desarrollo es tratado como código (Development Environment as Code), permitiendo que herramientas, dependencias, configuraciones y servicios para el desarrollo se encuentren definidos, versionados y distribuidos en el código fuente.

Esta especificación permite solventar los siguientes problemas.
- Inconsistencias entre entornos de desarrollo.
- Conflictos entre versiones de dependencias.
- Configuración manual de herramientas.
- Contaminación del sistema anfitrión.

## Ecosistemas 

La especificación entrega diferentes elementos que permiten construir, distribuir y reutilizar entornos de desarrollo.

### Configuration.

Mecanismo para definir el entorno de desarrollo mediante un archivo `devcontainer.json`. Permite definir la [imagen base o pre-configurada](https://containers.dev/implementors/spec/#image-based), herramientas, [variables de entorno](https://containers.dev/implementors/spec/#environment-variables), puertos, [ciclos de vida](https://containers.dev/implementors/features/#lifecycle-hooks) etc que utilizar el contenedor de desarrollo.

```json
{
	"name": "Development Enviroment",
	"image": "mcr.microsoft.com/devcontainers/base:ubuntu"
}
```

### Features.

Unidades reutilizables de instalación y configuración que permite extender una imagen base. La 
### Templates.

### Images.

### CLI.
