---
api_specs:
- filename: stumpage-news-openapi.yml
  format: yaml
  label: Stumpage Data API
  slug: stumpage-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stumpage-news/openapi/stumpage-news-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: stumpage.news
  spf: true
hosts:
- cert_expires: Feb  3 15:56:05 2027 GMT
  host: stumpage.news
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stumpage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stumpage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stumpage
provider_slug: stumpage-news
slug: stumpage-news-domain-security
source_filename: stumpage-news-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stumpage.news\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 15:56:05 2027 GMT\n  hsts: false\ndomains:\n- domain: stumpage.news\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stumpage-news/security/stumpage-news-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Timber
- Forestry
- Prices
- Auctions
- Open Data
- Public Data
- MCP
---
