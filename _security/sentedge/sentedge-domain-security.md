---
api_specs:
- filename: sentedge-historical-api-openapi.yml
  format: yaml
  label: SentEdge Historical API
  slug: sentedge-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentedge/openapi/sentedge-historical-api-openapi.yml
- filename: sentedge-latest-api-openapi.yml
  format: yaml
  label: SentEdge Latest API
  slug: sentedge-latest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentedge/openapi/sentedge-latest-api-openapi.yml
- filename: sentedge-widget-api-openapi.yml
  format: yaml
  label: SentEdge Widget API
  slug: sentedge-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentedge/openapi/sentedge-widget-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: sentedge.com
  spf: true
hosts:
- cert_expires: Mar  5 14:28:05 2027 GMT
  host: www.sentedge.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SentEdge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SentEdge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SentEdge
provider_slug: sentedge
slug: sentedge-domain-security
source_filename: sentedge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sentedge.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 14:28:05 2027 GMT\n  hsts: false\ndomains:\n- domain: sentedge.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentedge/security/sentedge-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Cryptocurrency
- Sentiment
- Data
---
