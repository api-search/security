---
api_specs:
- filename: webanalyzer-dev-analyses-api-openapi.yml
  format: yaml
  label: WebAnalyzer Analyses API
  slug: webanalyzer-dev-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-analyses-api-openapi.yml
- filename: webanalyzer-dev-analyze-api-openapi.yml
  format: yaml
  label: WebAnalyzer Analyze API
  slug: webanalyzer-dev-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-analyze-api-openapi.yml
- filename: webanalyzer-dev-leaderboard-api-openapi.yml
  format: yaml
  label: WebAnalyzer Leaderboard API
  slug: webanalyzer-dev-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-leaderboard-api-openapi.yml
- filename: webanalyzer-dev-sandbox-api-openapi.yml
  format: yaml
  label: WebAnalyzer Sandbox API
  slug: webanalyzer-dev-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-sandbox-api-openapi.yml
- filename: webanalyzer-dev-webanalyzer-api-api-openapi.yml
  format: yaml
  label: WebAnalyzer WebAnalyzer API
  slug: webanalyzer-dev-webanalyzer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-webanalyzer-api-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: webanalyzer.dev
  spf: false
hosts:
- cert_expires: Feb 10 15:23:55 2027 GMT
  host: webanalyzer.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WebAnalyzer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WebAnalyzer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: WebAnalyzer
provider_slug: webanalyzer-dev
slug: webanalyzer-dev-domain-security
source_filename: webanalyzer-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webanalyzer.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:23:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: webanalyzer.dev\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webanalyzer-dev/security/webanalyzer-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Web Analytics
- SEO
- Performance
- Accessibility
- AI Readiness
---
