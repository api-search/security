---
api_specs:
- filename: encuadrado-horarios-disponibles-api-openapi.yml
  format: yaml
  label: Encuadrado Horarios disponibles API
  slug: encuadrado-horarios-disponibles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encuadrado/openapi/encuadrado-horarios-disponibles-api-openapi.yml
- filename: encuadrado-reservas-api-openapi.yml
  format: yaml
  label: Encuadrado Reservas API
  slug: encuadrado-reservas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encuadrado/openapi/encuadrado-reservas-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: encuadrado.com
  spf: true
hosts:
- cert_expires: Mar  7 06:52:22 2027 GMT
  host: www.encuadrado.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Encuadrado Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Encuadrado, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Encuadrado
provider_slug: encuadrado
slug: encuadrado-domain-security
source_filename: encuadrado-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.encuadrado.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:52:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: encuadrado.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/encuadrado/security/encuadrado-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Practice Management
- Scheduling
- Payments
- Invoicing
- Electronic Health Records
- Chile
- Mexico
---
