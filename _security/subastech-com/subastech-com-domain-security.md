---
api_specs:
- filename: subastech-com-adjudicaciones-api-openapi.yml
  format: yaml
  label: Subastech Adjudicaciones API
  slug: subastech-com-adjudicaciones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-adjudicaciones-api-openapi.yml
- filename: subastech-com-buscar-api-openapi.yml
  format: yaml
  label: Subastech Buscar API
  slug: subastech-com-buscar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-buscar-api-openapi.yml
- filename: subastech-com-informe-api-openapi.yml
  format: yaml
  label: Subastech Informe API
  slug: subastech-com-informe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-informe-api-openapi.yml
- filename: subastech-com-pay-api-openapi.yml
  format: yaml
  label: Subastech Pay API
  slug: subastech-com-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-pay-api-openapi.yml
- filename: subastech-com-provincias-api-openapi.yml
  format: yaml
  label: Subastech Provincias API
  slug: subastech-com-provincias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-provincias-api-openapi.yml
- filename: subastech-com-status-api-openapi.yml
  format: yaml
  label: Subastech Status API
  slug: subastech-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-status-api-openapi.yml
- filename: subastech-com-subastas-api-openapi.yml
  format: yaml
  label: Subastech Subastas API
  slug: subastech-com-subastas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-subastas-api-openapi.yml
- filename: subastech-com-tipos-api-openapi.yml
  format: yaml
  label: Subastech Tipos API
  slug: subastech-com-tipos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-tipos-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:hola@subastech.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-25'
    index:
    - alpn:
      - h2
      target: app.subastech.com
    published: true
  dnssec: true
  domain: subastech.com
  spf: true
hosts:
- cert_expires: Feb 15 20:52:01 2027 GMT
  host: subastech.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Subastech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Subastech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Subastech
provider_slug: subastech-com
slug: subastech-com-domain-security
source_filename: subastech-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: subastech.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:52:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: subastech.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:hola@subastech.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: true\n    index:\n    - target: app.subastech.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/subastech-com/security/subastech-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
