---
api_specs:
- filename: wallet-connectors-com-oidc-bridge-api-openapi.yml
  format: yaml
  label: Wallet Connectors OIDC Bridge API
  slug: wallet-connectors-com-oidc-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallet-connectors-com/openapi/wallet-connectors-com-oidc-bridge-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wallet-connectors.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openid4vc-hub.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 15:02:22 2027 GMT
  host: wallet-connectors.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 18:26:55 2027 GMT
  host: login.openid4vc-hub.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wallet Connectors Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wallet Connectors, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Wallet Connectors
provider_slug: wallet-connectors-com
slug: wallet-connectors-com-domain-security
source_filename: wallet-connectors-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wallet-connectors.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:02:22 2027 GMT\n  hsts: false\n- host: login.openid4vc-hub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 18:26:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: wallet-connectors.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: openid4vc-hub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wallet-connectors-com/security/wallet-connectors-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Identity
- Wallets
- Integration
- OpenID
---
