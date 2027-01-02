---
api_specs:
- filename: laboratory-love-checkouts-api-openapi.yml
  format: yaml
  label: Laboratory Love Checkouts API
  slug: laboratory-love-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laboratory-love/openapi/laboratory-love-checkouts-api-openapi.yml
- filename: laboratory-love-crowdfunding-api-openapi.yml
  format: yaml
  label: Laboratory Love Crowdfunding API
  slug: laboratory-love-crowdfunding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laboratory-love/openapi/laboratory-love-crowdfunding-api-openapi.yml
- filename: laboratory-love-reference-api-openapi.yml
  format: yaml
  label: Laboratory Love Reference API
  slug: laboratory-love-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laboratory-love/openapi/laboratory-love-reference-api-openapi.yml
- filename: laboratory-love-results-api-openapi.yml
  format: yaml
  label: Laboratory Love Results API
  slug: laboratory-love-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laboratory-love/openapi/laboratory-love-results-api-openapi.yml
- filename: laboratory-love-testing-orders-api-openapi.yml
  format: yaml
  label: Laboratory Love Testing orders API
  slug: laboratory-love-testing-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laboratory-love/openapi/laboratory-love-testing-orders-api-openapi.yml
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
  domain: laboratory.love
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 15:10:20 2027 GMT
  host: laboratory.love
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
- cert_expires: Jan 23 15:10:20 2027 GMT
  host: www.laboratory.love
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
name: Laboratory Love Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Laboratory Love, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Laboratory Love
provider_slug: laboratory-love
slug: laboratory-love-domain-security
source_filename: laboratory-love-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: laboratory.love\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:10:20 2027 GMT\n  hsts: false\n- host: www.laboratory.love\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:10:20 2027 GMT\n  hsts: false\ndomains:\n- domain: laboratory.love\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/laboratory-love/security/laboratory-love-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Consumer
- Testing
- Chemistry
- Open Data
---
