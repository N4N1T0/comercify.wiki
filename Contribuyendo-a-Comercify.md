Aquí tienes la traducción al español:

---

# Contribuyendo a Comercify

¡Antes que nada, gracias por considerar contribuir a Comercify! Personas como tú son las que hacen que este proyecto sea un recurso valioso para la comunidad de e-commerce. Estamos emocionados de ver tus contribuciones.

## Cómo añadir tu función de utilidad

Hemos intentado hacer que contribuir con tus propias funciones de utilidad sea lo más sencillo posible. Aquí tienes una guía paso a paso para empezar:

### Paso 1: Haz un Fork del Repositorio

Si eres nuevo en las contribuciones, primero necesitas **[[hacer un fork del repositorio](https://github.com/comercify-dev/comercify/fork)](https://github.com/comercify-dev/comercify/fork)**. Esto creará una copia del proyecto en tu propia cuenta de GitHub sobre la que podrás trabajar.

### Paso 2: Clona tu Fork

Ahora, clona tu repositorio bifurcado en tu máquina local:

```sh
git clone https://github.com/TU_USUARIO/comercify.git
cd comercify
```

### Paso 3: Crea una Nueva Rama

Crea una nueva rama para tu contribución. Un buen nombre de rama es descriptivo de la función que estás añadiendo.

```sh
git checkout -b feat/add-my-new-function
```

### Paso 4: Crea tu Módulo

Dentro del directorio `src`, crea una nueva carpeta con tu nombre de usuario de GitHub. Este será tu módulo personal donde podrás añadir tus funciones.

```sh
mkdir src/TU_USUARIO
```

### Paso 5: Añade tu Función y Pruebas

Dentro de tu nueva carpeta de módulo (`src/TU_USUARIO`), crea dos archivos:

1. `index.ts`: Aquí añadirás tu función de utilidad. ¡Asegúrate de exportarla!
2. `index.test.ts`: Aquí añadirás las pruebas de tu función usando `vitest`.

**Ejemplo de `index.ts`:**

```typescript
export const yourNewFunction = (name: string): string => {
  return `Hello, ${name}!`;
};
```

**Ejemplo de `index.test.ts`:**

```typescript
import { describe, it, expect } from 'vitest';
import { yourNewFunction } from './index';

describe('yourNewFunction', () => {
  it('should return a greeting', () => {
    expect(yourNewFunction('World')).toBe('Hello, World!');
  });
});
```

### Paso 6: Exporta tu Módulo

Abre el archivo `package.json` y añade tu nuevo módulo al campo `exports`. Esto hace que tu función esté disponible para cualquiera que use el paquete.

```json
"exports": {
  "./adrian": "./dist/adrian/index.js",
  "./TU_USUARIO": "./dist/TU_USUARIO/index.js"
},
```

### Paso 7: Compila y Prueba tus Cambios

Asegúrate de que todo funcione correctamente ejecutando los comandos de build y test:

```sh
pnpm build
pnpm test
```

### Paso 8: Envía un Pull Request

Cuando estés conforme con tus cambios, haz commit y súbelos a tu fork:

```sh
git add .
git commit -m "feat: Add my new function"
git push origin feat/add-my-new-function
```

Finalmente, ve a tu fork en GitHub y **[[abre un pull request](https://github.com/comercify-dev/comercify/pulls)](https://github.com/comercify-dev/comercify/pulls)**. ¡Lo revisaremos lo antes posible!

## Código de Conducta

Para garantizar una comunidad acogedora e inclusiva, tenemos un **[[Código de Conducta](https://chatgpt.com/c/CODE_OF_CONDUCT.md)](./CODE_OF_CONDUCT.md)** que todos los colaboradores deben seguir.

## Licencia

Al contribuir, aceptas que tus aportes estarán licenciados bajo la **[[Licencia MIT](https://chatgpt.com/c/LICENSE)](./LICENSE)** que cubre este proyecto.

---

Si quieres, puedo adaptarlo a un **tono más amigable y cercano para devs** para que sea más atractivo para colaboradores open source. ¿Quieres que lo haga?