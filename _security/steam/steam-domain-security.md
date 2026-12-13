---
api_specs:
- filename: steam-iplayerservice-api-openapi.yml
  format: yaml
  label: Steam IPlayerService API
  slug: steam-iplayerservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steam/openapi/steam-iplayerservice-api-openapi.yml
- filename: steam-isteamnews-api-openapi.yml
  format: yaml
  label: Steam ISteamNews API
  slug: steam-isteamnews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steam/openapi/steam-isteamnews-api-openapi.yml
- filename: steam-isteamuser-api-openapi.yml
  format: yaml
  label: Steam ISteamUser API
  slug: steam-isteamuser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steam/openapi/steam-isteamuser-api-openapi.yml
- filename: steam-isteamuserstats-api-openapi.yml
  format: yaml
  label: Steam ISteamUserStats API
  slug: steam-isteamuserstats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steam/openapi/steam-isteamuserstats-api-openapi.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:ssl-abuse@valvesoftware.com"
  - 0 issue "pki.goog"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: steampowered.com
  spf: true
- caa:
  - 0 iodef "mailto:ssl-abuse@valvesoftware.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: steam-api.com
  spf: true
hosts:
- cert_expires: Jan 18 17:29:10 2027 GMT
  host: store.steampowered.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 14 01:55:12 2027 GMT
  host: api.steampowered.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 12:19:38 2027 GMT
  host: partner.steam-api.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Steam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Steam, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Steam
provider_slug: steam
slug: steam-domain-security
source_filename: steam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: store.steampowered.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 17:29:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.steampowered.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 01:55:12 2027 GMT\n  hsts: null\n- host: partner.steam-api.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 12:19:38 2027 GMT\n  hsts: null\ndomains:\n- domain: steampowered.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:ssl-abuse@valvesoftware.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: steam-api.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:ssl-abuse@valvesoftware.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\
  \n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/steam/security/steam-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gaming
- Valve
- Distribution
- Steamworks
- Marketplace
- Web API
- Steam
- Video Games
---
