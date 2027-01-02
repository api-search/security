---
api_specs:
- filename: phishdestroy-io-agent-protocols-api-openapi.yml
  format: yaml
  label: PhishDestroy Agent Protocols API
  slug: phishdestroy-io-agent-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-agent-protocols-api-openapi.yml
- filename: phishdestroy-io-check-api-openapi.yml
  format: yaml
  label: PhishDestroy Check API
  slug: phishdestroy-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-check-api-openapi.yml
- filename: phishdestroy-io-intelligence-api-openapi.yml
  format: yaml
  label: PhishDestroy Intelligence API
  slug: phishdestroy-io-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-intelligence-api-openapi.yml
- filename: phishdestroy-io-meta-api-openapi.yml
  format: yaml
  label: PhishDestroy Meta API
  slug: phishdestroy-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-meta-api-openapi.yml
- filename: phishdestroy-io-probe-api-openapi.yml
  format: yaml
  label: PhishDestroy Probe API
  slug: phishdestroy-io-probe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-probe-api-openapi.yml
- filename: phishdestroy-io-report-intake-api-openapi.yml
  format: yaml
  label: PhishDestroy Report intake API
  slug: phishdestroy-io-report-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-report-intake-api-openapi.yml
- filename: phishdestroy-io-search-api-openapi.yml
  format: yaml
  label: PhishDestroy Search API
  slug: phishdestroy-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-search-api-openapi.yml
- filename: phishdestroy-io-stats-api-openapi.yml
  format: yaml
  label: PhishDestroy Stats API
  slug: phishdestroy-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-stats-api-openapi.yml
- filename: phishdestroy-io-feeds-api-openapi.yml
  format: yaml
  label: PhishDestroy Feeds API
  slug: phishdestroy-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-feeds-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: phishdestroy.io
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Feb 21 19:35:51 2027 GMT
  host: phishdestroy.io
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
name: PhishDestroy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PhishDestroy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PhishDestroy
provider_slug: phishdestroy-io
slug: phishdestroy-io-domain-security
source_filename: phishdestroy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phishdestroy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:35:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: phishdestroy.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phishdestroy-io/security/phishdestroy-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cybersecurity
- Threat Intelligence
- Phishing
- Blocklists
- Domains
- MCP
- Open Data
---
