---
api_specs:
- filename: coincover-backup-api-openapi.yml
  format: yaml
  label: Coincover Backup API
  slug: coincover-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-backup-api-openapi.yml
- filename: coincover-backups-api-openapi.yml
  format: yaml
  label: Coincover Backups API
  slug: coincover-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-backups-api-openapi.yml
- filename: coincover-key-api-openapi.yml
  format: yaml
  label: Coincover Key API
  slug: coincover-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-key-api-openapi.yml
- filename: coincover-keys-api-openapi.yml
  format: yaml
  label: Coincover Keys API
  slug: coincover-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-keys-api-openapi.yml
- filename: coincover-partner-api-openapi.yml
  format: yaml
  label: Coincover Partner API
  slug: coincover-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-partner-api-openapi.yml
- filename: coincover-secure-api-openapi.yml
  format: yaml
  label: Coincover Secure API
  slug: coincover-secure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-secure-api-openapi.yml
- filename: coincover-verification-api-openapi.yml
  format: yaml
  label: Coincover Verification API
  slug: coincover-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-verification-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coincover.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 19 20:12:35 2027 GMT
  host: www.coincover.com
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
- cert_expires: May 28 06:26:31 2027 GMT
  host: developer.coincover.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: orchestrator.control.coincover.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coincover Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coincover, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Coincover
provider_slug: coincover
slug: coincover-domain-security
source_filename: coincover-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.coincover.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 20:12:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.coincover.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 06:26:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: orchestrator.control.coincover.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: coincover.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coincover/security/coincover-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Security
- Recovery
- Fintech
---
