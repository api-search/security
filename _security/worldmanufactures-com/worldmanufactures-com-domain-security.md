---
api_specs:
- filename: worldmanufactures-com-read-api-openapi.yml
  format: yaml
  label: Worldmanufactures Read API
  slug: worldmanufactures-com-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldmanufactures-com/openapi/worldmanufactures-com-read-api-openapi.yml
- filename: worldmanufactures-com-write-api-openapi.yml
  format: yaml
  label: Worldmanufactures Write API
  slug: worldmanufactures-com-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldmanufactures-com/openapi/worldmanufactures-com-write-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: worldmanufactures.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 05:29:21 2027 GMT
  host: worldmanufactures.com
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
name: Worldmanufactures Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Worldmanufactures, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Worldmanufactures
provider_slug: worldmanufactures-com
slug: worldmanufactures-com-domain-security
source_filename: worldmanufactures-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: worldmanufactures.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 05:29:21 2027 GMT\n  hsts: false\ndomains:\n- domain: worldmanufactures.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worldmanufactures-com/security/worldmanufactures-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- B2B
- Manufacturing
- Sourcing
- RFQ
- Procurement
- A2A
- Machinery
- Directory
---
