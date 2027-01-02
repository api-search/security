---
api_specs:
- filename: alfil-co-b-squeda-api-openapi.yml
  format: yaml
  label: Alfil Búsqueda API
  slug: alfil-co-b-squeda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-b-squeda-api-openapi.yml
- filename: alfil-co-congreso-api-openapi.yml
  format: yaml
  label: Alfil Congreso API
  slug: alfil-co-congreso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-congreso-api-openapi.yml
- filename: alfil-co-contrataci-n-api-openapi.yml
  format: yaml
  label: Alfil Contratación API
  slug: alfil-co-contrataci-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-contrataci-n-api-openapi.yml
- filename: alfil-co-electoral-api-openapi.yml
  format: yaml
  label: Alfil Electoral API
  slug: alfil-co-electoral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-electoral-api-openapi.yml
- filename: alfil-co-finanzas-api-openapi.yml
  format: yaml
  label: Alfil Finanzas API
  slug: alfil-co-finanzas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-finanzas-api-openapi.yml
- filename: alfil-co-geograf-as-api-openapi.yml
  format: yaml
  label: Alfil Geografías API
  slug: alfil-co-geograf-as-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-geograf-as-api-openapi.yml
- filename: alfil-co-partidos-api-openapi.yml
  format: yaml
  label: Alfil Partidos API
  slug: alfil-co-partidos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-partidos-api-openapi.yml
- filename: alfil-co-pol-ticos-api-openapi.yml
  format: yaml
  label: Alfil Políticos API
  slug: alfil-co-pol-ticos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-pol-ticos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alfil.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 06:02:18 2027 GMT
  host: alfil.co
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 15 06:02:18 2027 GMT
  host: api.alfil.co
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Alfil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alfil, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Alfil
provider_slug: alfil-co
slug: alfil-co-domain-security
source_filename: alfil-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alfil.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:02:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.alfil.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:02:18 2027 GMT\n  hsts: null\ndomains:\n- domain: alfil.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alfil-co/security/alfil-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Politics
- Colombia
- Elections
- Public Procurement
- Data Analysis
- Intelligence
---
