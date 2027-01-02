---
api_specs:
- filename: proofledger-io-proofs-api-openapi.yml
  format: yaml
  label: ProofLedger Proofs API
  slug: proofledger-io-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofledger-io/openapi/proofledger-io-proofs-api-openapi.yml
- filename: proofledger-io-verification-api-openapi.yml
  format: yaml
  label: ProofLedger Verification API
  slug: proofledger-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofledger-io/openapi/proofledger-io-verification-api-openapi.yml
- filename: proofledger-io-webhooks-api-openapi.yml
  format: yaml
  label: ProofLedger Webhooks API
  slug: proofledger-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofledger-io/openapi/proofledger-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: proofledger.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 03:37:47 2027 GMT
  host: proofledger.io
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
name: ProofLedger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProofLedger, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ProofLedger
provider_slug: proofledger-io
slug: proofledger-io-domain-security
source_filename: proofledger-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proofledger.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:37:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: proofledger.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proofledger-io/security/proofledger-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Proof of Existence
- Timestamping
- Blockchain
- Polygon
- Hashing
- Digital Evidence
- Webhook
- MCP
- Agent Run Receipts
---
