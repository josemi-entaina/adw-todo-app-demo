# Cambiar Fondo a Azul Claro

**ADW ID:** 4ef45c85
**Fecha:** 2026-03-05
**Especificacion:** /home/jmdiez/Trabajo/cursos/adw-todo-app-demo/trees/issue-2/.issues/2/plan.md

## Overview

Se modificó el color de fondo global de la aplicación de gris claro (#f5f5f5) a azul claro (#e3f2fd) para proporcionar una estética más fresca y moderna sin comprometer la legibilidad.

## Que se Construyo

- Cambio de color de fondo global de la aplicación a azul claro Material Design (Blue 50)

## Implementacion Tecnica

### Ficheros Modificados

- `frontend/src/index.css`: Se actualizó la propiedad `background-color` del selector `body` de `#f5f5f5` a `#e3f2fd`

### Cambios Clave

- Se modificó una sola línea CSS (línea 17) en el archivo de estilos globales
- El color elegido (#e3f2fd) corresponde a Blue 50 de Material Design
- El cambio se aplica automáticamente a toda la aplicación ya que `index.css` se importa en `main.jsx`
- Se mantiene el contraste adecuado con el texto oscuro (#333) y los componentes con fondo blanco

## Como Usar

1. La aplicación ahora muestra automáticamente el nuevo fondo azul claro
2. No se requiere ninguna acción adicional del usuario o configuración
3. Todos los componentes existentes (tarjetas, formularios, etc.) siguen funcionando igual, solo el fondo de página ha cambiado

## Configuracion

No se requiere configuración adicional. El cambio es automático y global.

## Testing

- Los tests existentes del frontend y backend deben seguir pasando sin modificaciones
- Verificar visualmente que:
  - El fondo de la aplicación es azul claro
  - El texto mantiene buena legibilidad
  - Los componentes con fondo blanco (`.app`) destacan sobre el nuevo fondo

Comandos de validación:
- `cd frontend && npm test` - Validar tests del frontend
- `cd backend && bin/rails test` - Validar tests del backend

## Notas

- El color #e3f2fd (Blue 50) fue seleccionado por su suavidad y compatibilidad con Material Design
- Alternativas consideradas si se desea ajustar:
  - `#bbdefb` (Blue 100 - más intenso)
  - `#e1f5fe` (Light Blue 50 - más hacia cyan)
  - `#e8f4fc` (azul claro personalizado)
- Este cambio es puramente visual y no afecta la funcionalidad de la aplicación
