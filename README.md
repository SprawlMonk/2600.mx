# 2600 CDMX

Página de las reuniones 2600 en la Ciudad de México: logo, una cita de Alan J. Perlis y créditos. HTML y CSS sin dependencias.

## Estructura

```
public_html/
  index.html
  css/style.css
  img/2600CDMX-logo.png
.cpanel.yml   despliegue automático en cPanel (Git Version Control)
```

## Despliegue

Al hacer push al repositorio que cPanel tiene enlazado, `.cpanel.yml` copia `index.html`, la hoja de estilos y el logo a `public_html` del hosting.
