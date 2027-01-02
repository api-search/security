---
api_specs:
- filename: asyncapi.yml
  format: yaml
  label: Gumroad v2 API
  slug: v2-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/gumroad/refs/heads/main/asyncapi.yml
- filename: gumroad-openapi-generated.yml
  format: yaml
  label: Gumroad API
  slug: gumroad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumroad/openapi/_ae-authored/gumroad-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gumroad.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Mar  2 22:47:34 2027 GMT
  host: gumroad.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 22:47:34 2027 GMT
  host: app.gumroad.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 22:47:34 2027 GMT
  host: api.gumroad.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gumroad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gumroad, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gumroad
provider_slug: gumroad
slug: gumroad-domain-security
source_filename: gumroad-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gumroad.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 22:47:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.gumroad.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 22:47:34 2027 GMT\n  hsts: false\n- host: api.gumroad.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 22:47:34 2027 GMT\n  hsts: null\ndomains:\n- domain: gumroad.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gumroad/security/gumroad-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Commerce
- Creator Economy
- Digital Products
- Membership
- License Keys
- Affiliates
- E-Commerce
---
