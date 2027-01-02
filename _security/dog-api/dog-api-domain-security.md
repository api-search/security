---
api_specs:
- filename: dog-api-breeds-api-openapi.yml
  format: yaml
  label: Dog API Breeds API
  slug: dog-api-breeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dog-api/openapi/dog-api-breeds-api-openapi.yml
- filename: dog-api-images-api-openapi.yml
  format: yaml
  label: Dog API Images API
  slug: dog-api-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dog-api/openapi/dog-api-images-api-openapi.yml
- filename: dog-api-info-api-openapi.yml
  format: yaml
  label: Dog API Info API
  slug: dog-api-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dog-api/openapi/dog-api-info-api-openapi.yml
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
  domain: dog.ceo
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 12:21:57 2027 GMT
  host: dog.ceo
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
name: Dog API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dog API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dog API
provider_slug: dog-api
slug: dog-api-domain-security
source_filename: dog-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dog.ceo\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:21:57 2027 GMT\n  hsts: false\ndomains:\n- domain: dog.ceo\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dog-api/security/dog-api-domain-security.yml
summary_line: TLSv1.3
tags:
- Dogs
- Image
- Open Data
- Open Source
---
