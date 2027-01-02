---
api_specs:
- filename: europeana-record-api-openapi.yml
  format: yaml
  label: Europeana Record API
  slug: europeana-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/europeana/openapi/europeana-record-api-openapi.yml
- filename: europeana-search-api-openapi.yml
  format: yaml
  label: Europeana Search API
  slug: europeana-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/europeana/openapi/europeana-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: europeana.eu
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: europeana.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 10:19:45 2027 GMT
  host: pro.europeana.eu
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 10:19:45 2027 GMT
  host: api.europeana.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Europeana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Europeana, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Europeana
provider_slug: europeana
slug: europeana-domain-security
source_filename: europeana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: europeana.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\n- host: pro.europeana.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:19:45 2027 GMT\n  hsts: null\n- host: api.europeana.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:19:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: europeana.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/europeana/security/europeana-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Archives
- Cultural Heritage
- Europe
- Library
- Museums
- Search
- OAI-PMH
---
