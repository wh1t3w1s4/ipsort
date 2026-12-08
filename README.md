# ipsort

Clasificador de direcciones IP por línea de comandos: privada/pública, proveedor cloud/CDN
conocido (rangos estáticos + heurística por ASN/organización), proxy/VPN y geolocalización.
Sin dependencias más allá de la librería estándar de Python.

Nace como la herramienta de inteligencia de IPs que usa [Nexrecon](https://github.com/wh1t3w1s4/nexrecon)
(`--json` es el contrato que consume), pero es completamente independiente — útil en
cualquier flujo de recon/pentesting donde haga falta decidir rápido "¿esta IP es el target
real, o estoy mirando un CDN?".

## Instalación

```bash
git clone https://github.com/wh1t3w1s4/ipsort
cd ipsort
chmod +x ipsort
sudo mv ipsort /usr/local/bin/   # o cualquier carpeta en tu PATH
```

Requiere Python 3.10+. Sin dependencias de terceros — todo con la librería estándar
(`ipaddress`, `socket`, `urllib.request`, `json`, `argparse`, `concurrent.futures`).

## Uso

```bash
ipsort <IP> [<IP2> ...] [--offline] [--json] [--no-color] [--timeout N]
```

| Opción | Descripción |
|---|---|
| `--offline` | No consulta servicios externos (GeoIP vía ip-api.com, DNS inverso). Solo clasificación por rango IP estático y tipo de dirección |
| `--json` | Salida en JSON (una lista, un objeto por IP), pensada para scripting — sin color ni prosa |
| `--no-color` | Desactiva colores ANSI en la salida de texto |
| `--timeout N` | Timeout en segundos para las consultas de red (por defecto: 5) |

Acepta varias IPs en una sola llamada (se analizan en paralelo, hasta 8 hilos):

```bash
ipsort 1.1.1.1
ipsort 192.168.1.1 10.0.0.1 8.8.8.8
ipsort --offline 104.16.0.1
ipsort --json 1.1.1.1 8.8.8.8
```

## Qué detecta

- **Tipo de dirección**: privada (RFC 1918/ULA), loopback, link-local, reservada, multicast,
  no especificada, o pública.
- **Proveedor cloud/CDN por rango IP**: Cloudflare, Google/GCP, Amazon AWS, Microsoft Azure,
  Oracle Cloud, DigitalOcean, OVH, Hetzner, Linode/Akamai, Vultr, Alibaba Cloud, Scaleway,
  Contabo — rangos CIDR estáticos (IPv4 e IPv6), orientativos y no exhaustivos: un proveedor
  grande rota y amplía sus bloques constantemente.
- **Hosting por ASN/organización**: si la IP no cae en ningún rango estático pero su
  ISP/organización (vía GeoIP) contiene una palabra clave conocida de proveedor cloud/hosting
  (más de 30 patrones: AWS, GCP, Azure, DigitalOcean, OVH, Hetzner, Leaseweb, IONOS,
  Rackspace...), igualmente se marca como hosting.
- **Proxy/VPN**: señalado por el propio proveedor de GeoIP.
- **DNS inverso (PTR)** y **geolocalización** (país, región, ciudad, ISP, organización, ASN)
  vía [ip-api.com](https://ip-api.com) (gratuito, sin API key).

Todo lo que necesita red (GeoIP, rDNS) es opcional y resiliente: con `--offline`, o si la
consulta falla/se agota el timeout, el resto de la clasificación sigue funcionando con lo que
da el propio rango IP.

## Salida JSON

Cada IP produce un objeto con, entre otros, estos campos:

```json
{
  "valid": true,
  "ip": "104.16.1.1",
  "version": 4,
  "private_label": null,
  "range_provider": "Cloudflare",
  "reverse_dns": "...",
  "geo": { "country": "...", "isp": "...", "org": "...", "as": "...", "...": "..." },
  "asn_hosting_hit": null,
  "is_hosting": true,
  "is_proxy_or_vpn": false,
  "verdict": "hosting_o_proxy"
}
```

`is_hosting` es siempre un booleano real (no solo "verdadero o ausente"); `verdict` es uno
de `"privada"`, `"hosting_o_proxy"`, `"residencial_o_isp"`.

## Uso responsable

Solo consulta servicios públicos de información de IP (ip-api.com), nunca el objetivo
directamente. Pensado como utilidad de apoyo en auditorías, bug bounty y pentesting con
autorización.
