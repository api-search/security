---
api_specs:
- filename: es-pera-estado-api-openapi.yml
  format: yaml
  label: ES·pera API Estado API
  slug: es-pera-estado-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/es-pera/openapi/es-pera-estado-api-openapi.yml
- filename: es-pera-hospitales-api-openapi.yml
  format: yaml
  label: ES·pera API Hospitales API
  slug: es-pera-hospitales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/es-pera/openapi/es-pera-hospitales-api-openapi.yml
- filename: es-pera-listas-auton-micas-api-openapi.yml
  format: yaml
  label: ES·pera API Listas autonómicas API
  slug: es-pera-listas-auton-micas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/es-pera/openapi/es-pera-listas-auton-micas-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: es-pera.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 10:46:50 2027 GMT
  host: es-pera.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ES·pera API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ES·pera API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ES·pera API
provider_slug: es-pera
slug: es-pera-domain-security
source_filename: es-pera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: es-pera.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:46:50 2027 GMT\n  hsts: false\ndomains:\n- domain: es-pera.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/es-pera/security/es-pera-domain-security.yml
summary_line: TLSv1.3
tags:
- Healthcare
- Open Data
- Waiting Lists
- hospital activity
- Spain
- Public Sector
- Government Data
- SNS
---
