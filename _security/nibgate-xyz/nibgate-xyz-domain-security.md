---
api_specs:
- filename: nibgate-xyz-discovery-api-openapi.yml
  format: yaml
  label: Nibgate Discovery API
  slug: nibgate-xyz-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibgate-xyz/openapi/nibgate-xyz-discovery-api-openapi.yml
- filename: nibgate-xyz-jev-api-openapi.yml
  format: yaml
  label: Nibgate JEV API
  slug: nibgate-xyz-jev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibgate-xyz/openapi/nibgate-xyz-jev-api-openapi.yml
- filename: nibgate-xyz-ledger-api-openapi.yml
  format: yaml
  label: Nibgate Ledger API
  slug: nibgate-xyz-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibgate-xyz/openapi/nibgate-xyz-ledger-api-openapi.yml
- filename: nibgate-xyz-platform-api-openapi.yml
  format: yaml
  label: Nibgate Platform API
  slug: nibgate-xyz-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibgate-xyz/openapi/nibgate-xyz-platform-api-openapi.yml
- filename: nibgate-xyz-reputation-api-openapi.yml
  format: yaml
  label: Nibgate Reputation API
  slug: nibgate-xyz-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibgate-xyz/openapi/nibgate-xyz-reputation-api-openapi.yml
- filename: nibgate-xyz-tips-api-openapi.yml
  format: yaml
  label: Nibgate Tips API
  slug: nibgate-xyz-tips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibgate-xyz/openapi/nibgate-xyz-tips-api-openapi.yml
- filename: nibgate-xyz-unlocks-api-openapi.yml
  format: yaml
  label: Nibgate Unlocks API
  slug: nibgate-xyz-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibgate-xyz/openapi/nibgate-xyz-unlocks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nibgate.xyz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 12:25:10 2027 GMT
  host: nibgate.xyz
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
- cert_expires: Feb  5 12:22:20 2027 GMT
  host: docs.nibgate.xyz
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
- cert_expires: Mar  6 23:01:39 2027 GMT
  host: api.nibgate.xyz
  hsts: null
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
name: Nibgate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nibgate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nibgate
provider_slug: nibgate-xyz
slug: nibgate-xyz-domain-security
source_filename: nibgate-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nibgate.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 12:25:10 2027 GMT\n  hsts: false\n- host: docs.nibgate.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 12:22:20 2027 GMT\n  hsts: false\n- host: api.nibgate.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:01:39 2027 GMT\n  hsts: null\ndomains:\n- domain: nibgate.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nibgate-xyz/security/nibgate-xyz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Paid Content
- USDC
- Arc
- Content Discovery
---
