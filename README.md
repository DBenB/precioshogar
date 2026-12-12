# Monitor de precios del hogar

Herramienta personal de **solo lectura** que sigue precios públicos de artículos
para el hogar (Liverpool, Soriana y Mercado Libre vía su API oficial) y los
compara con los datos abiertos de PROFECO *Quién es Quién en los Precios*.

- No compra, no publica ni vende nada; no usa datos de cuentas de usuario.
- Consulta a un ritmo pausado y solo información pública.
- Señales: **COMPRA FUERTE** cuando el precio está en o debajo del mínimo de
  PROFECO de 12 meses o del mínimo histórico propio; **COMPRA** cuando está cerca.

El sitio (https://dbenb.github.io/precioshogar/) es una página estática generada desde una base de datos local.
