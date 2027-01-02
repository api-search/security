---
api_specs:
- filename: sommelier-integrations-api-openapi.yml
  format: yaml
  label: Sommelier Integrations API
  slug: sommelier-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sommelier/openapi/sommelier-integrations-api-openapi.yml
- filename: sommelier-protocol-api-openapi.yml
  format: yaml
  label: Sommelier Protocol API
  slug: sommelier-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sommelier/openapi/sommelier-protocol-api-openapi.yml
- filename: sommelier-vault-data-api-openapi.yml
  format: yaml
  label: Sommelier Vault Data API
  slug: sommelier-vault-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sommelier/openapi/sommelier-vault-data-api-openapi.yml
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
  domain: somm.finance
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sommelier.finance
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 17:33:09 2027 GMT
  host: www.somm.finance
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 20:57:02 2027 GMT
  host: api.sommelier.finance
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sommelier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sommelier, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Sommelier
provider_slug: sommelier
slug: sommelier-domain-security
source_filename: sommelier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.somm.finance\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:33:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sommelier.finance\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 20:57:02 2027 GMT\n  hsts: false\ndomains:\n- domain: somm.finance\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sommelier.finance\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sommelier/security/sommelier-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Web3
- DeFi
- Blockchain
- Ethereum
- Vault
- Yield
- Analytics
- Cryptocurrency
---
