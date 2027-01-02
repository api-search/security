---
api_specs:
- filename: finderlaunch-com-launches-api-openapi.yml
  format: yaml
  label: Finder Launch Launches API
  slug: finderlaunch-com-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finderlaunch-com/openapi/finderlaunch-com-launches-api-openapi.yml
- filename: finderlaunch-com-products-api-openapi.yml
  format: yaml
  label: Finder Launch Products API
  slug: finderlaunch-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finderlaunch-com/openapi/finderlaunch-com-products-api-openapi.yml
- filename: finderlaunch-com-reference-api-openapi.yml
  format: yaml
  label: Finder Launch Reference API
  slug: finderlaunch-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finderlaunch-com/openapi/finderlaunch-com-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: finderlaunch.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 04:35:38 2027 GMT
  host: finderlaunch.com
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
name: Finder Launch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finder Launch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Finder Launch
provider_slug: finderlaunch-com
slug: finderlaunch-com-domain-security
source_filename: finderlaunch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finderlaunch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 04:35:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: finderlaunch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finderlaunch-com/security/finderlaunch-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Platform
- Startups
- Product Launch
- Community
---
