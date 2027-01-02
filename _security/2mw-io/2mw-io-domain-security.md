---
api_specs:
- filename: 2mw-io-account-api-openapi.yml
  format: yaml
  label: Two Minute Warning Account API
  slug: 2mw-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-account-api-openapi.yml
- filename: 2mw-io-brand-protection-api-openapi.yml
  format: yaml
  label: Two Minute Warning Brand protection API
  slug: 2mw-io-brand-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-brand-protection-api-openapi.yml
- filename: 2mw-io-bulk-and-provenance-api-openapi.yml
  format: yaml
  label: Two Minute Warning Bulk and provenance API
  slug: 2mw-io-bulk-and-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-bulk-and-provenance-api-openapi.yml
- filename: 2mw-io-composite-record-and-compare-api-openapi.yml
  format: yaml
  label: Two Minute Warning Composite record and compare API
  slug: 2mw-io-composite-record-and-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-composite-record-and-compare-api-openapi.yml
- filename: 2mw-io-deltas-api-openapi.yml
  format: yaml
  label: Two Minute Warning Deltas API
  slug: 2mw-io-deltas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-deltas-api-openapi.yml
- filename: 2mw-io-first-party-analysis-api-openapi.yml
  format: yaml
  label: Two Minute Warning First-party analysis API
  slug: 2mw-io-first-party-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-first-party-analysis-api-openapi.yml
- filename: 2mw-io-graph-api-openapi.yml
  format: yaml
  label: Two Minute Warning Graph API
  slug: 2mw-io-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-graph-api-openapi.yml
- filename: 2mw-io-indicators-and-infrastructure-api-openapi.yml
  format: yaml
  label: Two Minute Warning Indicators and infrastructure API
  slug: 2mw-io-indicators-and-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-indicators-and-infrastructure-api-openapi.yml
- filename: 2mw-io-lookups-api-openapi.yml
  format: yaml
  label: Two Minute Warning Lookups API
  slug: 2mw-io-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-lookups-api-openapi.yml
- filename: 2mw-io-ransomware-and-news-api-openapi.yml
  format: yaml
  label: Two Minute Warning Ransomware and news API
  slug: 2mw-io-ransomware-and-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-ransomware-and-news-api-openapi.yml
- filename: 2mw-io-resolve-and-identifiers-api-openapi.yml
  format: yaml
  label: Two Minute Warning Resolve and identifiers API
  slug: 2mw-io-resolve-and-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-resolve-and-identifiers-api-openapi.yml
- filename: 2mw-io-taxii-2-1-api-openapi.yml
  format: yaml
  label: Two Minute Warning TAXII 2.1 API
  slug: 2mw-io-taxii-2-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-taxii-2-1-api-openapi.yml
- filename: 2mw-io-team-api-openapi.yml
  format: yaml
  label: Two Minute Warning Team API
  slug: 2mw-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-team-api-openapi.yml
- filename: 2mw-io-vulnerability-intelligence-api-openapi.yml
  format: yaml
  label: Two Minute Warning Vulnerability intelligence API
  slug: 2mw-io-vulnerability-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-vulnerability-intelligence-api-openapi.yml
- filename: 2mw-io-watchlist-alerts-api-openapi.yml
  format: yaml
  label: Two Minute Warning Watchlist alerts API
  slug: 2mw-io-watchlist-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-watchlist-alerts-api-openapi.yml
- filename: 2mw-io-webhooks-api-openapi.yml
  format: yaml
  label: Two Minute Warning Webhooks API
  slug: 2mw-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 2mw.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 23:12:05 2027 GMT
  host: 2mw.io
  hsts: true
  hsts_max_age: 15768000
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
name: Two Minute Warning Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Two Minute Warning, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Two Minute Warning
provider_slug: 2mw-io
slug: 2mw-io-domain-security
source_filename: 2mw-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 2mw.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:12:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: 2mw.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/2mw-io/security/2mw-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Threat Intelligence
- Cybersecurity
- Vulnerabilities
- MCP
- TAXII
- Malware Analysis
- Ransomware
---
