# Paso Sereno

**Diseño UX/UI y prototipado en Figma · Jhair Maldonado · 2026**

Paso Sereno propone caminatas nocturnas gratuitas en grupo por Lima. Diseñé un recorrido para comparar rutas, conocer el papel de los guías y reservar un lugar desde el celular o la computadora.

[Abrir en escritorio](https://www.figma.com/proto/t2x54HBZG9rPUPcYSghA9L/Paso-Sereno?node-id=162-1790&starting-point-node-id=162%3A1790&scaling=scale-down) · [Abrir en móvil](https://www.figma.com/proto/t2x54HBZG9rPUPcYSghA9L/Paso-Sereno?node-id=162-1864&starting-point-node-id=162%3A1864&scaling=scale-down)

![Portada de Paso Sereno con la próxima caminata en Barranco y los accesos a las rutas y la reserva](../../public/paso-sereno/escritorio.webp)

## Cómo elegir una caminata

El recorrido más largo dura 110 minutos y el más corto, 75. Para que quien visita la página pueda decidir si una salida encaja con su horario y su ritmo, agrupé la fecha, hora, distancia, duración y cupos en la misma tarjeta. La sección de seguridad explica quién marca el ritmo y quién acompaña al final del grupo.

![Comparación de las caminatas de Barranco, Miraflores y Centro con sus horarios, ritmo y cupos de ejemplo](../../public/paso-sereno/caminatas.webp)

## Cómo mantuve la selección en móvil

Al principio, tocar el campo Ruta seleccionaba Barranco aunque la persona hubiera elegido otra caminata. Separé la acción de abrir el selector de la acción de elegir una opción. Ahora se puede consultar otra fecha y volver al formulario sin perder la ruta original.

<p>
  <img src="../../public/paso-sereno/movil.webp" alt="Portada móvil con los botones de reserva y exploración en columna" width="234" align="top" />
  <img src="../../public/paso-sereno/selector.webp" alt="Selector con las tres fechas de ejemplo y la opción Cancelar" width="300" align="top" />
</p>

## Prueba el recorrido

1. Entra en **Ver caminatas**, filtra por **Miraflores** y pulsa **Reservar mi lugar**.
2. Abre **Ruta** y pulsa **Cancelar**. El formulario debe conservar Miraflores.
3. Intenta reservar sin completar los demás campos. Revisa los mensajes junto a **Nombre** y **WhatsApp**.
4. Toca ambos campos para cargar datos de ejemplo y confirma. Comprueba la ruta, la fecha y la hora.
5. Pulsa **Ver otras caminatas**. Vuelve a aparecer la lista completa y puedes iniciar otra reserva.

El prototipo simula los datos, los cupos y la confirmación. No registra reservas ni envía mensajes de WhatsApp. Los testimonios son ilustrativos.

## Sistema de diseño

Organicé siete secciones reutilizables con variantes de escritorio y móvil. Los modos claro y oscuro comparten la estructura. Las variables de Figma controlan los filtros, la ruta elegida y los estados de error y confirmación.

[Volver al portafolio](../../README.md)
