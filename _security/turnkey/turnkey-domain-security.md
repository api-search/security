---
api_specs:
- filename: turnkey-organizations-api-openapi.yml
  format: yaml
  label: Turnkey Organizations API
  slug: turnkey-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turnkey/openapi/turnkey-organizations-api-openapi.yml
- filename: turnkey-private-keys-api-openapi.yml
  format: yaml
  label: Turnkey Private Keys API
  slug: turnkey-private-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turnkey/openapi/turnkey-private-keys-api-openapi.yml
- filename: turnkey-signing-api-openapi.yml
  format: yaml
  label: Turnkey Signing API
  slug: turnkey-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turnkey/openapi/turnkey-signing-api-openapi.yml
- filename: turnkey-users-policies-api-openapi.yml
  format: yaml
  label: Turnkey Users & Policies API
  slug: turnkey-users-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turnkey/openapi/turnkey-users-policies-api-openapi.yml
- filename: turnkey-wallets-api-openapi.yml
  format: yaml
  label: Turnkey Wallets API
  slug: turnkey-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turnkey/openapi/turnkey-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: turnkey.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 31 02:51:51 2027 GMT
  host: www.turnkey.com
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
- cert_expires: Feb 13 07:50:56 2027 GMT
  host: docs.turnkey.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 19:51:19 2027 GMT
  host: api.turnkey.com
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
name: Turnkey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turnkey, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Turnkey
provider_slug: turnkey
slug: turnkey-domain-security
source_filename: turnkey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.turnkey.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 02:51:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.turnkey.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:50:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.turnkey.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:51:19 2027 GMT\n  hsts: null\ndomains:\n- domain: turnkey.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turnkey/security/turnkey-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Wallets
- Key Management
- Signing
- Secure Enclaves
---
