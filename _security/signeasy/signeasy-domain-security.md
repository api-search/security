---
api_specs:
- filename: signeasy-embedded-api-openapi.yml
  format: yaml
  label: Signeasy Embedded API
  slug: signeasy-embedded-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signeasy/openapi/signeasy-embedded-api-openapi.yml
- filename: signeasy-envelopes-api-openapi.yml
  format: yaml
  label: Signeasy Envelopes API
  slug: signeasy-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signeasy/openapi/signeasy-envelopes-api-openapi.yml
- filename: signeasy-originals-api-openapi.yml
  format: yaml
  label: Signeasy Originals API
  slug: signeasy-originals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signeasy/openapi/signeasy-originals-api-openapi.yml
- filename: signeasy-templates-api-openapi.yml
  format: yaml
  label: Signeasy Templates API
  slug: signeasy-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signeasy/openapi/signeasy-templates-api-openapi.yml
- filename: signeasy-users-api-openapi.yml
  format: yaml
  label: Signeasy Users API
  slug: signeasy-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signeasy/openapi/signeasy-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: signeasy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - hubspot
  - microsoft
  - postman
hosts:
- cert_expires: Mar  2 00:16:35 2027 GMT
  host: signeasy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:55:50 2027 GMT
  host: docs.signeasy.com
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
- cert_expires: Mar 14 11:51:38 2027 GMT
  host: api.signeasy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Signeasy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signeasy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Signeasy
provider_slug: signeasy
slug: signeasy-domain-security
source_filename: signeasy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signeasy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:16:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.signeasy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:55:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.signeasy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:51:38 2027 GMT\n  hsts: null\ndomains:\n- domain: signeasy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n \
  \ - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signeasy/security/signeasy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- Documents
- Contract Management
- Embedded Signing
- Templates
- Webhook
---
