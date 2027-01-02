---
api_specs:
- filename: myself-md-blog-api-openapi.yml
  format: yaml
  label: myself.md Blog API
  slug: myself-md-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myself-md/openapi/myself-md-blog-api-openapi.yml
- filename: myself-md-dataset-catalog-api-openapi.yml
  format: yaml
  label: myself.md Dataset Catalog API
  slug: myself-md-dataset-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myself-md/openapi/myself-md-dataset-catalog-api-openapi.yml
- filename: myself-md-queries-api-openapi.yml
  format: yaml
  label: myself.md Queries API
  slug: myself-md-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myself-md/openapi/myself-md-queries-api-openapi.yml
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
  domain: myself.md
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 11:29:30 2027 GMT
  host: myself.md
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
name: myself.md Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for myself.md, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: myself.md
provider_slug: myself-md
slug: myself-md-domain-security
source_filename: myself-md-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: myself.md\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:29:30 2027 GMT\n  hsts: false\ndomains:\n- domain: myself.md\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myself-md/security/myself-md-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Health
- Personal Data
- Mobile App
- Open Source
- AI Integration
---
