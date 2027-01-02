---
api_specs:
- filename: measuredsize-com-brand-size-api-openapi.yml
  format: yaml
  label: Measured Size Brand Size API
  slug: measuredsize-com-brand-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measuredsize-com/openapi/measuredsize-com-brand-size-api-openapi.yml
- filename: measuredsize-com-brands-api-openapi.yml
  format: yaml
  label: Measured Size Brands API
  slug: measuredsize-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measuredsize-com/openapi/measuredsize-com-brands-api-openapi.yml
- filename: measuredsize-com-size-api-openapi.yml
  format: yaml
  label: Measured Size Size API
  slug: measuredsize-com-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measuredsize-com/openapi/measuredsize-com-size-api-openapi.yml
- filename: measuredsize-com-translate-api-openapi.yml
  format: yaml
  label: Measured Size Translate API
  slug: measuredsize-com-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measuredsize-com/openapi/measuredsize-com-translate-api-openapi.yml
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
  domain: measuredsize.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 02:31:18 2027 GMT
  host: measuredsize.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 22:11:57 2027 GMT
  host: api.measuredsize.com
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
name: Measured Size Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Measured Size, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Measured Size
provider_slug: measuredsize-com
slug: measuredsize-com-domain-security
source_filename: measuredsize-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: measuredsize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 02:31:18 2027 GMT\n  hsts: false\n- host: api.measuredsize.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:11:57 2027 GMT\n  hsts: false\ndomains:\n- domain: measuredsize.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/measuredsize-com/security/measuredsize-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Bra Size
- E-Commerce
- Privacy
- Chrome Extension
- iOS App
---
