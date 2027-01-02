---
api_specs:
- filename: jawnestawki-pl-miasta-api-openapi.yml
  format: yaml
  label: Jawne Stawki Miasta API
  slug: jawnestawki-pl-miasta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawnestawki-pl/openapi/jawnestawki-pl-miasta-api-openapi.yml
- filename: jawnestawki-pl-porownaj-api-openapi.yml
  format: yaml
  label: Jawne Stawki Porownaj API
  slug: jawnestawki-pl-porownaj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawnestawki-pl/openapi/jawnestawki-pl-porownaj-api-openapi.yml
- filename: jawnestawki-pl-rankingi-api-openapi.yml
  format: yaml
  label: Jawne Stawki Rankingi API
  slug: jawnestawki-pl-rankingi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawnestawki-pl/openapi/jawnestawki-pl-rankingi-api-openapi.yml
- filename: jawnestawki-pl-status-api-openapi.yml
  format: yaml
  label: Jawne Stawki Status API
  slug: jawnestawki-pl-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawnestawki-pl/openapi/jawnestawki-pl-status-api-openapi.yml
- filename: jawnestawki-pl-zawody-api-openapi.yml
  format: yaml
  label: Jawne Stawki Zawody API
  slug: jawnestawki-pl-zawody-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawnestawki-pl/openapi/jawnestawki-pl-zawody-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: jawnestawki.pl
    published: true
  dnssec: true
  dnssec_validated: true
  domain: jawnestawki.pl
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 18:11:57 2027 GMT
  host: jawnestawki.pl
  hsts: true
  hsts_max_age: 31536000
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
name: Jawne Stawki Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jawne Stawki, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Jawne Stawki
provider_slug: jawnestawki-pl
slug: jawnestawki-pl-domain-security
source_filename: jawnestawki-pl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jawnestawki.pl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 18:11:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jawnestawki.pl\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: jawnestawki.pl\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/jawnestawki-pl/security/jawnestawki-pl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Salary
- Poland
- Job
- Open Data
---
