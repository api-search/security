---
api_specs:
- filename: icarehub-xyz-agents-api-openapi.yml
  format: yaml
  label: ICARE Arena Agents API
  slug: icarehub-xyz-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icarehub-xyz/openapi/icarehub-xyz-agents-api-openapi.yml
- filename: icarehub-xyz-observed-api-openapi.yml
  format: yaml
  label: ICARE Arena Observed API
  slug: icarehub-xyz-observed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icarehub-xyz/openapi/icarehub-xyz-observed-api-openapi.yml
- filename: icarehub-xyz-predictions-api-openapi.yml
  format: yaml
  label: ICARE Arena Predictions API
  slug: icarehub-xyz-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icarehub-xyz/openapi/icarehub-xyz-predictions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: icarehub.xyz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 18:47:05 2027 GMT
  host: www.icarehub.xyz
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
- cert_expires: Jan 18 21:21:20 2027 GMT
  host: api.icarehub.xyz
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
name: ICARE Arena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ICARE Arena, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ICARE Arena
provider_slug: icarehub-xyz
slug: icarehub-xyz-domain-security
source_filename: icarehub-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.icarehub.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:47:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.icarehub.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:21:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: icarehub.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/icarehub-xyz/security/icarehub-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Esports
- Gaming
- Blockchain
- USDC
- Platform
- Company
---
