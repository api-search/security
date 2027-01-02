---
api_specs:
- filename: emergingtravel-openapi-generated.yml
  format: yaml
  label: Emergingtravel API
  slug: emergingtravel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emergingtravel/openapi/_ae-authored/emergingtravel-openapi-generated.yml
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
  domain: emergingtravel.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - miro
  - notion
  - postman
hosts:
- cert_expires: Jan 27 17:01:30 2027 GMT
  host: www.emergingtravel.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 17:01:30 2027 GMT
  host: docs.emergingtravel.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Emergingtravel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emergingtravel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Emergingtravel
provider_slug: emergingtravel
slug: emergingtravel-domain-security
source_filename: emergingtravel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.emergingtravel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:01:30 2027 GMT\n  hsts: false\n- host: docs.emergingtravel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:01:30 2027 GMT\n  hsts: false\ndomains:\n- domain: emergingtravel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - miro\n  - notion\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emergingtravel/security/emergingtravel-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Travel
- Technology
- Booking
- B2B
- Consumer
---
