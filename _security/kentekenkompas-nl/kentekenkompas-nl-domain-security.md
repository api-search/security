---
api_specs:
- filename: kentekenkompas-nl-answers-api-openapi.yml
  format: yaml
  label: KentekenKompas Answers API
  slug: kentekenkompas-nl-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-answers-api-openapi.yml
- filename: kentekenkompas-nl-discovery-api-openapi.yml
  format: yaml
  label: KentekenKompas Discovery API
  slug: kentekenkompas-nl-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-discovery-api-openapi.yml
- filename: kentekenkompas-nl-fuel-api-openapi.yml
  format: yaml
  label: KentekenKompas Fuel API
  slug: kentekenkompas-nl-fuel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-fuel-api-openapi.yml
- filename: kentekenkompas-nl-models-api-openapi.yml
  format: yaml
  label: KentekenKompas Models API
  slug: kentekenkompas-nl-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-models-api-openapi.yml
- filename: kentekenkompas-nl-provenance-api-openapi.yml
  format: yaml
  label: KentekenKompas Provenance API
  slug: kentekenkompas-nl-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-provenance-api-openapi.yml
- filename: kentekenkompas-nl-search-api-openapi.yml
  format: yaml
  label: KentekenKompas Search API
  slug: kentekenkompas-nl-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-search-api-openapi.yml
- filename: kentekenkompas-nl-terms-api-openapi.yml
  format: yaml
  label: KentekenKompas Terms API
  slug: kentekenkompas-nl-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-terms-api-openapi.yml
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
  domain: kentekenkompas.nl
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 24 23:59:59 2027 GMT
  host: kentekenkompas.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 18:16:15 2027 GMT
  host: api.kentekenkompas.nl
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
name: KentekenKompas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KentekenKompas, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: KentekenKompas
provider_slug: kentekenkompas-nl
slug: kentekenkompas-nl-domain-security
source_filename: kentekenkompas-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kentekenkompas.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kentekenkompas.nl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:16:15 2027 GMT\n  hsts: false\ndomains:\n- domain: kentekenkompas.nl\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kentekenkompas-nl/security/kentekenkompas-nl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automotive
- Data
- Netherlands
- Vehicles
---
