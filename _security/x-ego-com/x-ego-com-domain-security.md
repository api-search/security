---
api_specs:
- filename: x-ego-com-proof-of-human-api-openapi.yml
  format: yaml
  label: X-EGO Proof Of Human API
  slug: x-ego-com-proof-of-human-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x-ego-com/openapi/x-ego-com-proof-of-human-api-openapi.yml
- filename: x-ego-com-verify-action-api-openapi.yml
  format: yaml
  label: X-EGO Verify Action API
  slug: x-ego-com-verify-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x-ego-com/openapi/x-ego-com-verify-action-api-openapi.yml
- filename: x-ego-com-verify-proof-api-openapi.yml
  format: yaml
  label: X-EGO Verify Proof API
  slug: x-ego-com-verify-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x-ego-com/openapi/x-ego-com-verify-proof-api-openapi.yml
- filename: x-ego-com-well-known-api-openapi.yml
  format: yaml
  label: X-EGO .well Known API
  slug: x-ego-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x-ego-com/openapi/x-ego-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: x-ego.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 11:04:34 2027 GMT
  host: x-ego.com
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
- cert_expires: Jan 23 23:29:09 2027 GMT
  host: api.x-ego.com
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
name: X-EGO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for X-EGO, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: X-EGO
provider_slug: x-ego-com
slug: x-ego-com-domain-security
source_filename: x-ego-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: x-ego.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:04:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.x-ego.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:29:09 2027 GMT\n  hsts: false\ndomains:\n- domain: x-ego.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/x-ego-com/security/x-ego-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Human Verification
- Artificial Intelligence
- Privacy
- Cryptography
---
