---
api_specs:
- filename: vaultbags-app-agent-api-openapi.yml
  format: yaml
  label: VaultBags Agent API
  slug: vaultbags-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaultbags-app/openapi/vaultbags-app-agent-api-openapi.yml
- filename: vaultbags-app-well-known-api-openapi.yml
  format: yaml
  label: VaultBags .well Known API
  slug: vaultbags-app-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaultbags-app/openapi/vaultbags-app-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vaultbags.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 08:24:38 2027 GMT
  host: vaultbags.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VaultBags Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VaultBags, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: VaultBags
provider_slug: vaultbags-app
slug: vaultbags-app-domain-security
source_filename: vaultbags-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vaultbags.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:24:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vaultbags.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vaultbags-app/security/vaultbags-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Treasury
- Tokens
- NFT
- Finance
---
