---
api_specs:
- filename: certnode-io-receipts-api-openapi.yml
  format: yaml
  label: CertNode Receipts API
  slug: certnode-io-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certnode-io/openapi/certnode-io-receipts-api-openapi.yml
- filename: certnode-io-search-api-openapi.yml
  format: yaml
  label: CertNode Search API
  slug: certnode-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certnode-io/openapi/certnode-io-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: certnode.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 12:05:08 2027 GMT
  host: certnode.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CertNode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CertNode, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CertNode
provider_slug: certnode-io
slug: certnode-io-domain-security
source_filename: certnode-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: certnode.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 12:05:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: certnode.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/certnode-io/security/certnode-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptography
- Provenance
- Chargebacks
- Payments
- Timestamping
- AI Agents
- Verification
---
