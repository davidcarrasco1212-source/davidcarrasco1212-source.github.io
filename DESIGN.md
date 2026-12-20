# DESIGN.md — Taxi Alicante Aeropuerto

Normas de diseño y textos de la web (y de todo lo que se publique del taxi: ficha de Google, directorios, flyers, mensajes).
Cada norma viene de una corrección de David. "Por qué (inferido)" = motivo deducido, no confirmado por él.

## Copy

- **La marca es siempre "Taxi Alicante Aeropuerto". Nunca otro nombre y nunca el nombre personal de David.**
  Por qué (inferido): es el nombre que eligió y coincide con la ficha de Google y el dominio.
  <!-- 2026-12-10: "NO LLAMES AL TAXI TAXI BLAU MACHO, ES UNA MIERDA DE NOMBRE"; "Otra cosa que no lleve mi nombre ni 24 horas" -->

- **Nunca escribir "24 horas", "24h" ni "24/7". El horario publicado es 18:00–9:00 todos los días.**
  Aplica a todo lo que se publique del taxi, no solo a la web.
  Por qué: "por si la gente se enfada cuando duermo".
  <!-- 2026-12-10: "que no lleve mi nombre ni 24 horas por si la gente se enfada cuando duermo"; 2026-12-17: "pon de horario de 18:00 a 9:00" -->

- **Contacto solo por teléfono (637 220 053) y WhatsApp (https://wa.me/34637220053). Nunca publicar un email, ni en la web ni en directorios.**
  Por qué (inferido): las reservas entran por un único canal que David mira desde el coche.
  <!-- 2026-12-10: "Solo WhatsApp, sin email" -->

- **Formas de pago: efectivo o tarjeta. Nunca mencionar Bizum ni transferencias.**
  Por qué (inferido): los cobros son del negocio del titular de la licencia y así lo decidieron.
  <!-- 2026-12-17: "no vamos a cobrar por bizum" -->

- **Los precios se muestran siempre como "desde X €*" y siempre con la nota al pie.**
  Cálculo: Tarifa 1 de día laborable (urbana 2,20 € + 1,35 €/km; interurbana 2,20 € + 1,46 €/km), desde el punto más cercano del origen hasta la entrada del municipio de destino, redondeado hacia abajo al euro.
  Nota obligatoria: "* Precio mínimo orientativo con la tarifa oficial de día laborable (Tarifa 1), desde el punto más cercano hasta la entrada del municipio de destino. El precio final lo marca el taxímetro. De noche, en fin de semana y en festivos se aplica la Tarifa 2."
  Por qué: lo pidió David; la nota evita que el cliente se sienta engañado cuando el taxímetro marque más.
  <!-- 2026-12-18: "Los precios ponlos desde el precio mas bajo desde el punto A al punto B, por ejemplo desde aeropuerto al principio de benidorm"; "Perfecto, pon esa nota al pie" -->

## Color

- **Paleta blanca y azul con los tokens de `:root`: `--bg #ffffff`, `--soft #f1f5fd`, `--line #dbe4f3`, `--ink #0c1a33`, `--blue #1450d2`, `--blue-deep #0a2f7a`. El verde `--wa #0e7a3f` solo en botones de WhatsApp.** Nunca introducir otros colores de marca.
  Por qué (inferido): imagen limpia y profesional.
  <!-- 2026-12-10: "quiero una web así parecida, pero mejor en blanco y azul" -->

## Imágenes

- **Nunca fotos de stock ni fotos de otros taxis. Solo gráficos propios (logo, portada, imágenes de publicaciones) o fotos reales del taxi de David (Škoda Enyaq blanco).**
  Por qué (inferido): que la ficha y la web parezcan un negocio real y distinto de la competencia.
  <!-- 2026-12-17: "Sí, por favor, quiero cosas menos genéricas" -->

- **Toda foto publicada (web, Google, directorios) lleva pixelados la matrícula y el número de licencia: placa, pegatina trasera y número de la puerta. Aplica a cualquier foto, no solo a las del taxi: tampoco caras de clientes.**
  Por qué (inferido): no exponer datos del vehículo ni de la licencia del titular.
  <!-- 2026-12-17: "Borra las matriculas y los numeros de licencia de todas las fotos y subelo todo" -->

## Comprobación automática

`.github/workflows/normas.yml` falla si algún `.html` contiene "24 horas"/"24h"/"24/7", un email, "Bizum" o un número con formato de DNI.
