---
api_specs:
- filename: growlet-io-benchmarks-api-openapi.yml
  format: yaml
  label: Growlet Benchmarks API
  slug: growlet-io-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-benchmarks-api-openapi.yml
- filename: growlet-io-ideas-api-openapi.yml
  format: yaml
  label: Growlet Ideas API
  slug: growlet-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-ideas-api-openapi.yml
- filename: growlet-io-startups-api-openapi.yml
  format: yaml
  label: Growlet Startups API
  slug: growlet-io-startups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-startups-api-openapi.yml
- filename: growlet-io-stats-api-openapi.yml
  format: yaml
  label: Growlet Stats API
  slug: growlet-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-stats-api-openapi.yml
- filename: growlet-io-verification-guide-api-openapi.yml
  format: yaml
  label: Growlet Verification Guide API
  slug: growlet-io-verification-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-verification-guide-api-openapi.yml
- filename: growlet-io-verified-api-openapi.yml
  format: yaml
  label: Growlet Verified API
  slug: growlet-io-verified-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-verified-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: growlet.io
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 21 16:13:29 2027 GMT
  host: growlet.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Growlet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Growlet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Growlet
provider_slug: growlet-io
slug: growlet-io-domain-security
source_filename: growlet-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: growlet.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:13:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: growlet.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/growlet-io/security/growlet-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Startups
- Revenue Verification
- Investor
- Benchmarks
- MCP
- Open Data
---
