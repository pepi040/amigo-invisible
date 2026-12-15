# Amigo invisible navideño

App web para organizar el amigo invisible de Navidad: cargás a los participantes, la app sortea quién le regala a quién y le manda a cada uno su resultado por WhatsApp.

**Usala acá:** https://pepi040.github.io/amigo-invisible/

Funciona en el celular y en la compu, no hace falta instalar nada ni crear una cuenta.

## Cómo se usa

1. **Personas.** Cargá el nombre y el WhatsApp de cada participante, o pegá una lista entera de una vez. Los números de Argentina se acomodan solos (549, el 15, el 0 de adelante) y la app avisa si falta la característica.
2. **Reglas (opcional).** Armá grupos de convivientes para que a nadie le toque alguien de su misma casa, o evitá que dos personas se regalen mutuamente. También podés poner presupuesto y fecha del intercambio.
3. **Mensaje.** Escribí el mensaje como quieras, con variables como `{nombre}`, `{presupuesto}` o `{fecha}`. Hay una vista previa con un ejemplo.
4. **Sorteo.** La app sortea respetando las reglas y te da un botón de WhatsApp por persona.

### Modos de envío

- **Sorpresa (recomendado):** cada persona recibe un enlace. Al abrirlo aparece un regalo que se abre y le muestra a quién le regala. El nombre no queda escrito en el chat.
- **Directo:** el nombre va escrito en el mensaje de WhatsApp.

## Cosas a tener en cuenta

- **El envío es semiautomático.** Cada botón abre WhatsApp con el número y el mensaje ya cargados, y el organizador toca enviar. Para mandar mensajes solos haría falta la API paga de WhatsApp Business, que solo acepta plantillas fijas aprobadas por Meta (y acá el mensaje se puede editar).
- **Los datos quedan en tu navegador.** No hay servidor: los nombres y teléfonos se guardan solo en el navegador de quien organiza.
- **El enlace sorpresa lleva el nombre ofuscado, no cifrado.** A simple vista no se lee, pero quien organiza podría abrir los enlaces y enterarse. Es un juego de confianza.

## Detalles técnicos

- Es un solo archivo, [`index.html`](index.html), con HTML, CSS y JavaScript. No tiene dependencias ni paso de compilación; solo carga las fuentes de Google Fonts.
- Para probarlo local alcanza con abrir `index.html` en el navegador.
- El sorteo usa el generador aleatorio criptográfico del navegador (`crypto.getRandomValues`), elige de forma uniforme entre todas las combinaciones válidas y antes de sortear comprueba si las reglas permiten algún resultado.
- Los enlaces sorpresa usan la dirección donde está publicada la página. `PUBLIC_URL` en `index.html` solo se usa cuando la página se abre desde un archivo local o dentro de otra página: si la publicás en otro lado, cambiala por tu dirección.
