---
api_specs:
- filename: searchwire-dev-openapi-generated.yml
  format: yaml
  label: Searchwire API
  slug: searchwire-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchwire-dev/openapi/_ae-authored/searchwire-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: searchwire.dev
  spf: false
hosts:
- cert_expires: Jan  7 19:59:21 2027 GMT
  host: searchwire.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Searchwire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Searchwire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Searchwire
provider_slug: searchwire-dev
slug: searchwire-dev-domain-security
source_filename: searchwire-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: searchwire.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 19:59:21 2027 GMT\n  hsts: false\ndomains:\n- domain: searchwire.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/searchwire-dev/security/searchwire-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SEO
- Keyword Data
- Marketing
- Data
---
