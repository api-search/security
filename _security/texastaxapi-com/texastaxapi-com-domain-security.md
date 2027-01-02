---
api_specs:
- filename: texastaxapi-com-counties-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Counties API
  slug: texastaxapi-com-counties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-counties-api-openapi.yml
- filename: texastaxapi-com-lookup-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Lookup API
  slug: texastaxapi-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-lookup-api-openapi.yml
- filename: texastaxapi-com-meta-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Meta API
  slug: texastaxapi-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-meta-api-openapi.yml
- filename: texastaxapi-com-parcels-api-openapi.yml
  format: yaml
  label: TexasTaxAPI Parcels API
  slug: texastaxapi-com-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texastaxapi-com/openapi/texastaxapi-com-parcels-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: texastaxapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 01:09:06 2027 GMT
  host: texastaxapi.com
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
- cert_expires: Feb  1 01:08:39 2027 GMT
  host: api.texastaxapi.com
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
name: TexasTaxAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TexasTaxAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: TexasTaxAPI
provider_slug: texastaxapi-com
slug: texastaxapi-com-domain-security
source_filename: texastaxapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: texastaxapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 01:09:06 2027 GMT\n  hsts: false\n- host: api.texastaxapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 01:08:39 2027 GMT\n  hsts: null\ndomains:\n- domain: texastaxapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/texastaxapi-com/security/texastaxapi-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Tax
- Property
- Texas
---
