---
api_specs:
- filename: zkme-auth-api-openapi.yml
  format: yaml
  label: zkMe Auth API
  slug: zkme-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zkme/openapi/zkme-auth-api-openapi.yml
- filename: zkme-kyt-api-openapi.yml
  format: yaml
  label: zkMe KYT API
  slug: zkme-kyt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zkme/openapi/zkme-kyt-api-openapi.yml
- filename: zkme-zkkyb-api-openapi.yml
  format: yaml
  label: zkMe zkKYB API
  slug: zkme-zkkyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zkme/openapi/zkme-zkkyb-api-openapi.yml
- filename: zkme-zkkyc-api-openapi.yml
  format: yaml
  label: zkMe zkKYC API
  slug: zkme-zkkyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zkme/openapi/zkme-zkkyc-api-openapi.yml
- filename: zkme-zkobs-api-openapi.yml
  format: yaml
  label: zkMe zkOBS API
  slug: zkme-zkobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zkme/openapi/zkme-zkobs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "mailto:contact@zk.me"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: zk.me
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 15:18:13 2027 GMT
  host: zk.me
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 20:19:44 2027 GMT
  host: docs.zk.me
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
- cert_expires: Feb  9 15:18:13 2027 GMT
  host: agw.zk.me
  hsts: null
  https: true
  https_record:
    alpn:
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
name: zkMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for zkMe, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: zkMe
provider_slug: zkme
slug: zkme-domain-security
source_filename: zkme-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zk.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:18:13 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.zk.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:19:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: agw.zk.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:18:13 2027 GMT\n  hsts: null\ndomains:\n- domain: zk.me\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild\
  \ \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"mailto:contact@zk.me\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zkme/security/zkme-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Web3
- Identity
- KYC
- KYB
- Compliance
- Zero Knowledge
- Decentralized Identity
- Anti-Sybil
- Transaction Monitoring
---
