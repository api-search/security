---
api_specs:
- filename: fireflyai-xyz-market-data-api-openapi.yml
  format: yaml
  label: CFTC COT Report - Commitments of Traders Market data API
  slug: fireflyai-xyz-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fireflyai-xyz/openapi/fireflyai-xyz-market-data-api-openapi.yml
- filename: fireflyai-xyz-premium-data-api-openapi.yml
  format: yaml
  label: CFTC COT Report - Commitments of Traders Premium data API
  slug: fireflyai-xyz-premium-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fireflyai-xyz/openapi/fireflyai-xyz-premium-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fireflyai.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 11:00:52 2027 GMT
  host: fireflyai.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CFTC COT Report - Commitments of Traders Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CFTC COT Report - Commitments of Traders, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: CFTC COT Report - Commitments of Traders
provider_slug: fireflyai-xyz
slug: fireflyai-xyz-domain-security
source_filename: fireflyai-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fireflyai.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:00:52 2027 GMT\n  hsts: null\ndomains:\n- domain: fireflyai.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fireflyai-xyz/security/fireflyai-xyz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Finance
- MarketData
- Futures
- COT
---
