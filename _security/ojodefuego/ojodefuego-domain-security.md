---
api_specs:
- filename: ojodefuego-estudio-api-openapi.yml
  format: yaml
  label: Ojo de Fuego Estudio API
  slug: ojodefuego-estudio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ojodefuego/openapi/ojodefuego-estudio-api-openapi.yml
- filename: ojodefuego-radar-api-openapi.yml
  format: yaml
  label: Ojo de Fuego Radar API
  slug: ojodefuego-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ojodefuego/openapi/ojodefuego-radar-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: ojodefuego.com
  spf: true
hosts:
- cert_expires: Jan 15 20:49:31 2027 GMT
  host: ojodefuego.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ojo de Fuego Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ojo de Fuego, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ojo de Fuego
provider_slug: ojodefuego
slug: ojodefuego-domain-security
source_filename: ojodefuego-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ojodefuego.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 20:49:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ojodefuego.com\n  dnssec: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ojodefuego/security/ojodefuego-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Education
- Recruiting
- Firefighter
- Spain
---
