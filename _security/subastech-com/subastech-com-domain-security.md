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
- bimi: true
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:hola@subastech.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: app.subastech.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: subastech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 20:52:01 2027 GMT
  host: subastech.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 07:13:11 2027 GMT
  host: app.subastech.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Subastech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Subastech, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Subastech
provider_slug: subastech-com
slug: subastech-com-domain-security
source_filename: subastech-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: subastech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:52:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.subastech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 07:13:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: subastech.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:hola@subastech.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n \
  \ spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: app.subastech.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/subastech-com/security/subastech-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
