# Guion llamada demo: mesa de servicio nivel 1 (ElevenLabs)

Genera cada línea como un archivo MP3 aparte, con el nombre exacto indicado, y guárdalos en tu carpeta **Descargas** dentro de una carpeta llamada `audios_llamada`.
Yo los sincronizo con la transcripción, agrego el sonido de teclado mientras Lina "consulta" y un leve ambiente de llamada.

- **Lina (agente):** voz Lina. Sugerencia: Stability 40 a 50, Similarity 75, Style 20 a 30, Speaker boost activado.
- **Usuario:** la voz masculina que ya usamos en nuestros audios (mismo voice ID).
- Modelo sugerido: Eleven Multilingual v2 o v3, español.

| Archivo | Quién | Texto |
|---|---|---|
| 01_lina.mp3 | Lina | Hola, soy Lina, asistente virtual de soporte de TI. ¿En qué te puedo ayudar? |
| 02_user.mp3 | Usuario | Hola, Lina. Mira que estoy intentando entrar al sistema, pero desde esta mañana no me deja. |
| 03_lina.mp3 | Lina | Uy, entiendo. ¿Te está apareciendo algún mensaje de error o simplemente no te deja iniciar sesión? |
| 04_user.mp3 | Usuario | Me dice que mi cuenta está bloqueada. Ya intenté varias veces. |
| 05_lina.mp3 | Lina | Ah, bueno. Hagamos algo. Voy a revisar si ya tienes una solicitud abierta relacionada con ese problema. |
| 06_lina.mp3 | Lina | No veo ninguna solicitud abierta por este problema. Si te parece, puedo generar un ticket para que el equipo de soporte revise el bloqueo. ¿Lo hacemos? |
| 07_user.mp3 | Usuario | Sí, por favor. |
| 08_lina.mp3 | Lina | Perfecto. Dame un momentico. |
| 09_lina.mp3 | Lina | Listo. Ya quedó registrada tu solicitud con el número TK-1042. Dejé anotado el mensaje de error y que el problema comenzó esta mañana, para que no tengas que volver a explicarlo. |
| 10_user.mp3 | Usuario | Ah, buenísimo. Muchas gracias. |
| 11_lina.mp3 | Lina | ¡Con mucho gusto! Si necesitas consultar el estado, aquí estaré para ayudarte. |

Tip para que suene menos robótico: escribe "momentico" y "Uy" tal cual, y si alguna línea sale muy plana, regenérala 2 o 3 veces y escoge la más natural.
