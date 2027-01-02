---
api_specs:
- filename: rolling-insights-com-openapi.yml
  format: yaml
  label: DataFeeds REST API
  slug: datafeeds-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolling-insights-com/openapi/rolling-insights-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: rolling-insights.com
  spf: true
hosts:
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: rolling-insights.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: docs.datafeeds.rolling-insights.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: rest.datafeeds.rolling-insights.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sports DataFeeds by Rolling Insights Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sports DataFeeds by Rolling Insights, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sports DataFeeds by Rolling Insights
provider_slug: rolling-insights-com
slug: rolling-insights-com-domain-security
source_filename: rolling-insights-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rolling-insights.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.datafeeds.rolling-insights.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: rest.datafeeds.rolling-insights.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: rolling-insights.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rolling-insights-com/security/rolling-insights-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports
- Sports Data
- Fantasy Sports
- Live Scores
- MCP
- Agent Skills
---
