# AstroLanzarote 2026 — guía del viaje de Maggie y Alex (22–28 jun)

App **pública e independiente**, en el estilo de la suite AstroTools (navy + dorado, planeta
con órbita y símbolo propio: un **volcán**). Guía de bolsillo, solo visualización, para movernos
por **Lanzarote** durante el viaje del **22 al 28 de junio de 2026** (alojamiento en La Santa).

## Qué es / qué NO es
- **Standalone.** Vive aparte, **fuera** del repo de AstroTools. **No** está en `shared/brand.js`,
  ni en el hub, ni en el `sitemap.xml` de la suite. No carga `../shared/*`.
- **Reutiliza el look & feel** de la familia, con **cabecera propia** (sin conmutador de apps) y
  **sin** `<astro-feedback>`. **Single `index.html` autocontenido** (CSS y JS dentro). **Solo castellano**.
- Distinta de la *AstroSonar* (festival) y de las apps internas de AstroTools.

## Estructura
```
AstroLanzarote2026/
├── index.html      ← toda la app (autocontenida)
├── og.jpg          ← preview 1200×630 (compartir por WhatsApp/redes)
├── robots.txt      ← indexable (es pública)
├── sitemap.xml     ← su propio sitemap
└── README.md       ← este archivo
```

## Secciones (pestañas)
**Hoy** (estado del viaje: cuenta atrás / día N de 7 / terminado, + plan del día) ·
**Agenda** (se abre por defecto en el día de hoy; selector de día L22→D28; cada día por momentos
🌅 Mañana / ☀️ Mediodía / 🌇 Tarde / 🌙 Noche; botón **Maps** y botón **ℹ️ Info** —modal con
historia y curiosidades— por sitio; reloj en vivo que **atenúa lo ya pasado** y **resalta lo que
está en marcha**) · **Fiestas** (Noche de San Juan del 23 jun —Haría, Arrecife, Playa Honda— y
Fiestas de La Vegueta/Tinajo del 25–27 jun, con Google Maps) · **Alojamiento** (Brisa del Mar,
Sotavento 5, La Santa) · **Coche** (CICAR,
reserva VU5XP) · **Reservas** (✈️ Vuelos Vueling, Timanfaya/Tremesana, ferry La Graciosa, delfines
WeWhale + comidas con reserva) · **Teléfonos** (112, CICAR, Timanfaya, WeWhale, taxi + WhatsApp).

## Datos editables (al principio del `<script>` de `index.html`)
- **`DIAS`** — array de días. Cada día: `id`, `d:[año,mes,día]`, `dow`, `dnum`, `titulo`, `items[]`.
  Cada item: `per` (`man|med|tar|noc`), `t`/`end` (hora, opcional), `name`, `place`,
  `maps` (texto que se convierte en enlace `?q=`), `info` (texto largo del modal ℹ️; párrafos
  separados por `\n\n`), `tel`, `wa`, `url`, `ico`, `key` (imprescindible), `tag` (`book`).
  El orden dentro de cada momento es el del array.
- **`PERIODOS`** — etiquetas e iconos de los momentos del día.
- **`GRUPO_WHATSAPP`** — vacío. Pon el número internacional sin signos (ej. `"34611223344"`) y
  aparece el botón directo al chat del grupo.

### Lógica de tiempo
- `itemWindow(day,it)` = ventana `[inicio,fin]` de cada item. Si tiene hora `t`, usa `t`→`end`
  (o +90 min); si NO tiene hora, usa la franja de su momento del día (`PERWIN`: man 7–12, med 12–16,
  tar 16–20, noc 20–24). Así **todos** los items se pueden marcar como pasados o en marcha.
- `tickAgenda()` (cada 30 s) marca **live** (verde) y **past** (atenuado) comparando `Date.now()`
  con `data-s`/`data-e`. Solo se muestra el indicador "🕒 Ahora…" si HOY cae dentro del viaje.
- La agenda se abre por defecto en el día de hoy (`findToday()` en el `init`).
- `updateStatus()` pinta el estado del hero; `renderHoy()` muestra el plan del día actual (o cuenta
  atrás si aún no empieza / despedida si ya terminó). El modal ℹ️ lo gestiona `openInfo/closeInfo`.

## Datos del viaje (confirmados / investigados jun 2026)
> **Privacidad:** al ser un repo público, NO se incluyen apellidos ni identificadores (DNI/NIE,
> permiso ni contraseña de la reserva de Timanfaya). Esos datos están solo en el email de la reserva.
- **Vuelos (Vueling):** ida lun 22 — BCN 08:30 → ACE 10:50 (VY2472); vuelta dom 28 — ACE 21:45 →
  BCN 01:45 +1 (VY2475). Lunes: **taxi en la puerta de casa a las 6:10** hacia el aeropuerto de BCN.
- **Alojamiento:** Brisa del Mar — C/ Sotavento 5, La Santa (Tinajo), 2ª planta, puerta blanca.
  Entrada lun 22; salida dom 28 a las 11:00. [Airbnb 21012416].
- **Coche:** CICAR, reserva **VU5XP**, Fiat 500 (o similar). Recogida 22/06 11:00 y devolución
  28/06 21:00 en **Aeropuerto T1**. 124,29 € · 928 822 900.
- **Timanfaya – Tremesana:** vie 26 jun 15:00–18:00 (ruta guiada gratuita, ya reservada). Encuentro
  en Plaza de los Remedios (Yaiza), llegar 14:45. Calzado cerrado + DNI. Info Centro de Visitantes
  Mancha Blanca: 928 118 042. (Permiso/contraseña: en el email, no se publican.)
- **Ferry La Graciosa (Líneas Romero):** mié 24. Órzola→Caleta de Sebo (~25 min). Salidas Órzola
  8:30/10:00/11:00/12:00/13:30/16:00/17:00/18:00. Plan: ida 10:00, vuelta 18:00. ~15 € i/v no residente.
- **Bicis La Graciosa:** LaGraciosaBike, Caleta de Sebo · 692 411 616.
- **Delfines WeWhale:** sáb 27 18:00, Puerto Calero (pantalán F) · 674 030 974.
- **Restaurantes con reserva:** Mirador de las Salinas (928 173 070, mar 23 20:00) · Casa Juan Ramón
  (627 835 239) · Bodega Stratvs (928 809 977, jue 25 17:00) · Munsoo/Soo (928 399 805, jue 25 21:00) ·
  Teleclub Ye (690 111 294).
- **Centros César Manrique/CACT:** Jardín de Cactus (Guatiza, 10–17h, 9 €) · Mirador del Río
  (10–17h, 9 €) · Fundación César Manrique (Taro de Tahíche, 10–17:30h, 10 €, 928 843 138).

> Horarios de comercios y excursiones **sujetos a cambios**: confirma por teléfono. Las horas sin
> dato concreto se muestran solo por momento del día (no se inventaron).

## Desarrollo / verificación
- Servir en local: config **`astrolanzarote2026`** de `.claude/launch.json` →
  `.claude/serve-lanzarote.ps1` (**puerto 3007**, para no chocar con `astrotools` en el 3000).
  Abrir `http://localhost:3007/`.
- Verificado (jun 2026): sin errores de consola; pestañas, selector de día, reloj en vivo, estado
  del hero, enlaces `tel:`/Maps/WhatsApp OK; `og.jpg`/`robots.txt`/`sitemap.xml` sirven 200.

## OG image
Generador (no vive en esta carpeta): **`.claude/gen-og-lanzarote.ps1`** (GDI+ desde PowerShell,
1200×630, JPEG calidad 82). Mismo estilo que las OG de la suite, con el **volcán** como símbolo.
⚠️ Windows PowerShell 5.1 lee los `.ps1` como ANSI: los textos con tildes se construyen con
códigos `[char]` para que no salgan mal. Ejecutar como `powershell -File ...` (no inline).

## Despliegue
**En vivo:** https://alex-sq-uh.github.io/AstroLanzarote2026/ (GitHub Pages, repo
`alex-sq-uh/AstroLanzarote2026`, rama `main` / raíz). Esa URL es la base del SEO/OG (constante en el
`<head>` y en `robots.txt`/`sitemap.xml`). Tras cada push, Pages tarda 1–2 min en actualizar.
**No hacer `git push` sin confirmación del dueño.**
