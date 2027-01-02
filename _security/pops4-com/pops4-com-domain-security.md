---
api_specs:
- filename: pops4-com-boards-api-openapi.yml
  format: yaml
  label: pops4-com Boards API
  slug: pops4-com-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pops4-com/openapi/pops4-com-boards-api-openapi.yml
- filename: pops4-com-companies-api-openapi.yml
  format: yaml
  label: pops4-com Companies API
  slug: pops4-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pops4-com/openapi/pops4-com-companies-api-openapi.yml
- filename: pops4-com-ledger-api-openapi.yml
  format: yaml
  label: pops4-com Ledger API
  slug: pops4-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pops4-com/openapi/pops4-com-ledger-api-openapi.yml
- filename: pops4-com-status-api-openapi.yml
  format: yaml
  label: pops4-com Status API
  slug: pops4-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pops4-com/openapi/pops4-com-status-api-openapi.yml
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
  domain: pops4.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 19:05:52 2027 GMT
  host: pops4.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 17 14:58:41 2027 GMT
  host: api.pops4.com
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
- cert_expires: Feb  8 04:56:50 2027 GMT
  host: www.pops4.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: pops4-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pops4-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: pops4-com
provider_slug: pops4-com
slug: pops4-com-domain-security
source_filename: pops4-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pops4.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 19:05:52 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.pops4.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:58:41 2027 GMT\n  hsts: false\n- host: www.pops4.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 04:56:50 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: pops4.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pops4-com/security/pops4-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Wholesale
- Corporate Gifts
- Branding
- B2B
---
