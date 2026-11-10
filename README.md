# http-vs-https-traffic-analysis

Lab that proves, with packet captures, why login forms must never travel over plain HTTP: the same credentials are readable in Wireshark over HTTP and unreadable over HTTPS (TLS 1.3).

## Demo

**HTTP (port 8080):** the login POST and its form fields in cleartext.

![HTTP filter](screenshots/http-filter.png)
![Cleartext credentials](screenshots/http-post-cleartext-credentials.png)

**HTTPS (port 8443):** the same login is only TLS 1.3 `Application Data`.

![TLS filter](screenshots/tls-filter.png)
![Encrypted application data](screenshots/tls-encrypted-application-data.png)

Full report (Spanish, 3 pages): [`report-es.pdf`](report-es.pdf)

## Architecture

```
Browser ──HTTP──► 127.0.0.1:8080 ──► nginx container (victim-http)    172.18.0.3:80
Browser ─HTTPS──► 127.0.0.1:8443 ──► nginx container (victim-https)   172.18.0.2:443  (self-signed cert)
                         ▲
                 Wireshark on the Docker bridge (br-…), filters: http / tls
```

## Results

From the captures above (Wireshark 4.2.2, Docker bridge interface):

| | HTTP | HTTPS |
|---|---|---|
| Login request visible | `POST /dashboard.html` | Only `Client Hello (SNI=localhost)` |
| Credentials visible | **Yes:** `user=admin`, `pass=admin` (`application/x-www-form-urlencoded`) | **No:** `Encrypted Application Data` |
| Protocol | HTTP/1.1 | TLS 1.3 |

## How to run

```bash
mkdir -p https_server/certs && openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -subj "/CN=localhost" -keyout https_server/certs/server.key -out https_server/certs/server.crt
docker compose up -d --build
# log in at http://127.0.0.1:8080 and https://127.0.0.1:8443 (admin / admin) while capturing
```

Capture on the Docker bridge interface (`ip link | grep br-`) and use the display filters `http` and `tls`. Stop with `docker compose down`.

## Observations and limitations

- The HTTP server answers the POST with `405 Not Allowed` (nginx does not accept POST on static files). It does not matter: the credentials were already sent in cleartext before the server replied.
- In the TLS 1.3 record, Wireshark shows `Version: TLS 1.2 (0x0303)`. That is expected: TLS 1.3 keeps the legacy record version for middlebox compatibility; the real version is negotiated in the handshake extensions.
- Plain HTTP sent to the HTTPS port returns `400 Bad Request`, visible in the `http` capture.
- Self-signed certificate: it protects confidentiality in the lab but gives no server authentication (browsers warn). The lab does not redirect HTTP → HTTPS or send HSTS.

## Security notes

- TLS keys are generated locally and git-ignored. A key committed by mistake in an early version was removed from the entire history.
- Ports are bound to `127.0.0.1`, so the deliberately vulnerable HTTP login is not exposed to the LAN.

## Recommendations (from the report)

1. Serve every page that handles authentication over HTTPS only, with an HTTP → HTTPS redirect and HSTS.
2. This addresses OWASP Top 10 2021 **A02 Cryptographic Failures** and **A07 Identification and Authentication Failures**.

## With more time

- Add a redirect and HSTS to show the fixed configuration side by side.
- Decrypt the TLS capture with `SSLKEYLOGFILE` to show what an endpoint (not the network) can see.
- Write a Suricata/Zeek rule that alerts on `password=` in cleartext HTTP POST bodies.

## License

[MIT](LICENSE)
