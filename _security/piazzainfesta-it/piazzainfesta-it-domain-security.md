---
api_specs:
- filename: piazzainfesta-it-categorie-api-openapi.yml
  format: yaml
  label: Piazza in Festa Categorie API
  slug: piazzainfesta-it-categorie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piazzainfesta-it/openapi/piazzainfesta-it-categorie-api-openapi.yml
- filename: piazzainfesta-it-comuni-api-openapi.yml
  format: yaml
  label: Piazza in Festa Comuni API
  slug: piazzainfesta-it-comuni-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piazzainfesta-it/openapi/piazzainfesta-it-comuni-api-openapi.yml
- filename: piazzainfesta-it-eventi-api-openapi.yml
  format: yaml
  label: Piazza in Festa Eventi API
  slug: piazzainfesta-it-eventi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piazzainfesta-it/openapi/piazzainfesta-it-eventi-api-openapi.yml
- filename: piazzainfesta-it-regioni-api-openapi.yml
  format: yaml
  label: Piazza in Festa Regioni API
  slug: piazzainfesta-it-regioni-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piazzainfesta-it/openapi/piazzainfesta-it-regioni-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: piazzainfesta.it
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 14:11:50 2027 GMT
  host: piazzainfesta.it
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
- cert_expires: Jan 31 14:11:50 2027 GMT
  host: api.piazzainfesta.it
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Piazza in Festa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Piazza in Festa, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Piazza in Festa
provider_slug: piazzainfesta-it
slug: piazzainfesta-it-domain-security
source_filename: piazzainfesta-it-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: piazzainfesta.it\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 14:11:50 2027 GMT\n  hsts: false\n- host: api.piazzainfesta.it\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 14:11:50 2027 GMT\n  hsts: false\ndomains:\n- domain: piazzainfesta.it\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/piazzainfesta-it/security/piazzainfesta-it-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Italian
- Event
- Mapping
- Open Data
- Community
---
