---
api_specs:
- filename: plainradar-com-news-api-openapi.yml
  format: yaml
  label: Plainradar News API
  slug: plainradar-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plainradar-com/openapi/plainradar-com-news-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: plainradar.com
  spf: true
hosts:
- cert_expires: Jan  2 14:32:36 2027 GMT
  host: plainradar.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plainradar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plainradar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Plainradar
provider_slug: plainradar-com
slug: plainradar-com-domain-security
source_filename: plainradar-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plainradar.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 14:32:36 2027 GMT\n  hsts: null\ndomains:\n- domain: plainradar.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plainradar-com/security/plainradar-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Topic tracking
---
