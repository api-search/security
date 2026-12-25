---
api_specs:
- filename: qbxchain-org-chain-json-api-openapi.yml
  format: yaml
  label: QBX Chain Chain.json API
  slug: qbxchain-org-chain-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qbxchain-org/openapi/qbxchain-org-chain-json-api-openapi.yml
- filename: qbxchain-org-core-api-openapi.yml
  format: yaml
  label: QBX Chain Core API
  slug: qbxchain-org-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qbxchain-org/openapi/qbxchain-org-core-api-openapi.yml
- filename: qbxchain-org-history-json-api-openapi.yml
  format: yaml
  label: QBX Chain History.json API
  slug: qbxchain-org-history-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qbxchain-org/openapi/qbxchain-org-history-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qbxchain.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 23:38:47 2027 GMT
  host: qbxchain.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QBX Chain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QBX Chain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: QBX Chain
provider_slug: qbxchain-org
slug: qbxchain-org-domain-security
source_filename: qbxchain-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qbxchain.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:38:47 2027 GMT\n  hsts: false\ndomains:\n- domain: qbxchain.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qbxchain-org/security/qbxchain-org-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Blockchain
- Testnet
- Post-Quantum Cryptography
- Block Explorer
- Read-Only API
---
