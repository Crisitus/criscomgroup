# Apartado UNDAKI (carta de presentación)

Publica la carta de UNDAKI en `https://criscomgroup.com.pe/undaki/carta` como un
**servicio aparte**. No toca la tienda, el ERP ni el backend de Criscom.

- `html/brilla/index.html`: propuesta para la noche en `/undaki/brilla/`, con enlaces a `#universitaria`, `#discoteca`, `#lounge` y `#electronica`. `/undaki/discotecas` redirige a la propuesta.
- `html/index.html`: carta de presentación en `/undaki/carta`.
- `html/assets/undaki-logo.svg`: logotipo que comparten la carta y la propuesta. Ambas páginas se sirven como archivos estáticos.
- `docker-compose.yml`: contenedor `under-carta` (nginx estático) en la red `shared-gateway`.
- El gateway (`deploy/nginx/criscomgroup.gateway.conf`) apunta la carta, la propuesta y sus assets a este contenedor. Las demás rutas de `/undaki` las recibe el servicio Next.js `under-app:3000`, también conectado a `shared-gateway`.
- Las URL anteriores de `/under` redirigen a la ruta equivalente en `/undaki` con el código 308 y conservan los parámetros.

## Publicar (en el servidor)

```bash
cd /root/criscom-current          # o donde esté el repo
git pull origin main
docker compose -f apartados/under/docker-compose.yml up -d
# copiar los bloques de UNDAKI y de redirecciones del gateway al archivo activo, luego:
docker exec toroloco-gateway nginx -t && docker exec toroloco-gateway nginx -s reload
curl -I https://criscomgroup.com.pe/undaki/carta
```

## Quitar

```bash
docker compose -f apartados/under/docker-compose.yml down
```
Retirar las reglas del servicio de cartas en el gateway y recargar nginx.
