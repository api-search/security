---
api_specs:
- filename: cleanfetch-dev-openapi.yml
  format: yaml
  label: CleanFetch API
  slug: cleanfetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanfetch-dev/openapi/cleanfetch-dev-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: cleanfetch.dev
  spf: true
hosts:
- cert_expires: Feb 27 22:33:05 2027 GMT
  host: cleanfetch.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CleanFetch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CleanFetch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CleanFetch
provider_slug: cleanfetch-dev
slug: cleanfetch-dev-domain-security
source_filename: cleanfetch-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cleanfetch.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:33:05 2027 GMT\n  hsts: false\ndomains:\n- domain: cleanfetch.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cleanfetch-dev/security/cleanfetch-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Web Scraping
- Social Data
- Public Data
- MCP
- Data Extraction
---
