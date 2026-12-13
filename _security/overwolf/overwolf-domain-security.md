---
api_specs:
- filename: overwolf-categories-api-openapi.yml
  format: yaml
  label: Overwolf Categories API
  slug: overwolf-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwolf/openapi/overwolf-categories-api-openapi.yml
- filename: overwolf-files-api-openapi.yml
  format: yaml
  label: Overwolf Files API
  slug: overwolf-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwolf/openapi/overwolf-files-api-openapi.yml
- filename: overwolf-games-api-openapi.yml
  format: yaml
  label: Overwolf Games API
  slug: overwolf-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwolf/openapi/overwolf-games-api-openapi.yml
- filename: overwolf-minecraft-api-openapi.yml
  format: yaml
  label: Overwolf Minecraft API
  slug: overwolf-minecraft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwolf/openapi/overwolf-minecraft-api-openapi.yml
- filename: overwolf-mods-api-openapi.yml
  format: yaml
  label: Overwolf Mods API
  slug: overwolf-mods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwolf/openapi/overwolf-mods-api-openapi.yml
- filename: overwolf-subscriptions-api-openapi.yml
  format: yaml
  label: Overwolf Subscriptions API
  slug: overwolf-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwolf/openapi/overwolf-subscriptions-api-openapi.yml
- filename: overwolf-usermods-api-openapi.yml
  format: yaml
  label: Overwolf User Mods API
  slug: overwolf-usermods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwolf/openapi/overwolf-usermods-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dnssec: false
  domain: overwolf.com
  spf: true
hosts:
- cert_expires: Jan 24 23:59:59 2027 GMT
  host: dev.overwolf.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Sep 21 23:59:59 2026 GMT
  host: www.overwolf.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Overwolf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Overwolf, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Overwolf
provider_slug: overwolf
slug: overwolf-domain-security
source_filename: overwolf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dev.overwolf.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 23:59:59 2027 GMT\n  hsts: false\n- host: www.overwolf.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Sep 21 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: overwolf.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/overwolf/security/overwolf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gaming
- In-Game Apps
- Overlays
- Mods
- Minecraft
- Game Content
- Developer Platform
- Catalog
---
