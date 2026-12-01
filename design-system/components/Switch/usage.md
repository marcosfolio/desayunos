# Switch — cuándo usarlo

Toggle binario con knob deslizante. Accesible: `role="checkbox"`, `aria-checked`, `aria-disabled`.

## Cuándo sí

- Preferencias on/off (notificaciones, modo oscuro, flags).

## Cuándo no

- Enviar un formulario o confirmar → `Button`.
- Seleccionar entre más de dos valores → `FilterButton` o `SelectInput`.

## Estados

- off: track `#ccc` · on: track `#4CAF50` con knob desplazado · disabled: opacidad 0.6, no responde.

## Notas

- ⚠️ Componente huérfano: implementado y testeado pero sin uso en vistas. Candidato a adoptar en preferencias o a retirar.
