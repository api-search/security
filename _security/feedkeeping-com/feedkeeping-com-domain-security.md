---
api_specs:
- filename: feedkeeping-com-brands-api-openapi.yml
  format: yaml
  label: Feedkeeping Brands API
  slug: feedkeeping-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeping-com/openapi/feedkeeping-com-brands-api-openapi.yml
- filename: feedkeeping-com-posts-api-openapi.yml
  format: yaml
  label: Feedkeeping Posts API
  slug: feedkeeping-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedkeeping-com/openapi/feedkeeping-com-posts-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: feedkeeping.com
  spf: true
hosts:
- cert_expires: Mar 11 06:58:42 2027 GMT
  host: feedkeeping.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Feedkeeping Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Feedkeeping, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Feedkeeping
provider_slug: feedkeeping-com
slug: feedkeeping-com-domain-security
source_filename: feedkeeping-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: feedkeeping.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 06:58:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: feedkeeping.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feedkeeping-com/security/feedkeeping-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Publishing
- Marketing
- Automation
---
