# Trama

Cuentas qué quieres llevar y Trama construye la app: datos, panel, botones y reglas. Aquí, todo se guarda en tu Home Assistant.

## Empezar

1. Arranca la aplicación y activa **Mostrar en la barra lateral**.
2. Toca **Trama** en la barra lateral. Entras con tu usuario de Home Assistant.
3. En Ajustes, conecta la IA. Lo hace una vez la primera persona que entra, y vale para toda la casa.

Cada persona con usuario en Home Assistant tiene su propio espacio privado y decide qué comparte.

## En el móvil

- Con la app de Home Assistant: toca Trama en la barra lateral.
- Con la app de Trama: elige **En mi Home Assistant** y entra con tu usuario. Si usas la dirección de fuera de casa, funciona en todas partes, también sin conexión.

## Copias de seguridad

Trama entra en las copias de Home Assistant. Durante la copia se para unos segundos. Las copias incluyen la clave de la IA: guárdalas cifradas.

## Avisos

Cuando salta una regla, el aviso llega a los móviles que tengas asignados a tu persona en Ajustes, Personas.

## Desde tus automatizaciones

Una regla «cuando avise otro servicio» da una dirección a la que puede llamar Home Assistant. Está en Reglas, y solo funciona desde dentro:

```yaml
rest_command:
  avisar_a_trama:
    url: "http://…:8099/api/hook/…"
    method: post
    content_type: application/json
    payload: '{"lavadora": "ha terminado"}'
```
