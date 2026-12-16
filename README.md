# Busterchat Web

Sitio web comercial informativo (estático) para **Busterchat**: CRM comercial por WhatsApp y panel web.

## Contenido

- `index.html` — landing comercial informativa.
- `privacy-policy/index.html` — política de privacidad (borrador informativo).
- `styles.css` — estilos globales.
- `script.js` — comportamiento mínimo de UI (menú móvil, año).

## Ver en local

No requiere build ni dependencias.

### Opción 1: abrir directo

Abre `index.html` en tu navegador.

### Opción 2: servidor local (recomendado)

Desde la raíz del proyecto:

```powershell
# Python
python -m http.server 8080

# o Node (si tienes npx)
npx serve .
```

Luego visita:

- `http://localhost:8080/`
- `http://localhost:8080/privacy-policy/`

## Nota legal

La política de privacidad es un **borrador informativo** y no constituye asesoría legal. Antes de publicar, completa:

- Razón social / nombre legal del responsable.
- País/jurisdicción y domicilio (si aplica).
- Correos oficiales de contacto/privacidad.
- Plazos reales de atención/eliminación.
- Proveedores e integraciones realmente vigentes.
