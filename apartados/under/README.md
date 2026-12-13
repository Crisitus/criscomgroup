# Apartado UNDAKI (carta de presentación)

Publica la carta de UNDAKI en `https://criscomgroup.com.pe/under` como un
**servicio aparte**. No toca la tienda, el ERP ni el backend de Criscom.

- `html/brilla/index.html`: propuesta para la noche (discotecas, rumba universitaria, clubes y lounges, electrónica) en `/under/brilla`. Cada sector tiene link propio: `#universitaria`, `#discoteca`, `#lounge`, `#electronica`. `/under/discotecas` redirige aquí.
- `html/index.html`: la carta, accesible también en `/under/carta`.
- `html/assets/undaki-logo.svg`: logotipo que comparten la carta y la propuesta. Ambas páginas se sirven como archivos estáticos.
- `docker-compose.yml`: contenedor `under-carta` (nginx estático) en la red `shared-gateway`.
- En el gateway (`deploy/nginx/criscomgroup.gateway.conf`) hay un bloque `/under` que apunta a este contenedor.
  Si el contenedor no está levantado, el gateway sigue funcionando y `/under` devuelve 502.

## Publicar (en el servidor)

```bash
cd /root/criscom-current          # o donde esté el repo
git pull origin main
docker compose -f apartados/under/docker-compose.yml up -d
# copiar el bloque /under del gateway al archivo que usa el gateway compartido, luego:
docker exec toroloco-gateway nginx -t && docker exec toroloco-gateway nginx -s reload
curl -I https://criscomgroup.com.pe/under/
```

## Quitar

```bash
docker compose -f apartados/under/docker-compose.yml down
```
Borrar el bloque `/under` del gateway y recargar nginx.
