---
api_specs:
- filename: octurasolutions-com-openapi-generated.yml
  format: yaml
  label: Octura Solutions API
  slug: octurasolutions-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octurasolutions-com/openapi/_ae-authored/octurasolutions-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: octurasolutions.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: octurasolutions.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 08:34:19 2027 GMT
  host: octurasolutions.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 20:40:13 2027 GMT
  host: dev.octurasolutions.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Octura Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Octura Solutions, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Octura Solutions
provider_slug: octurasolutions-com
slug: octurasolutions-com-domain-security
source_filename: octurasolutions-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: octurasolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:34:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.octurasolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:40:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: octurasolutions.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: octurasolutions.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/octurasolutions-com/security/octurasolutions-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Odoo
- ERP
- Implementation
- Consulting
---
