---
api_specs:
- filename: pound-one-openapi-generated.yml
  format: yaml
  label: pound.one API
  slug: pound-one-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pound-one/openapi/_ae-authored/pound-one-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pound.one
  spf: false
hosts:
- cert_expires: Jan  8 05:25:39 2027 GMT
  host: pound.one
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pound.one Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pound.one, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: pound.one
provider_slug: pound-one
slug: pound-one-domain-security
source_filename: pound-one-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pound.one\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 05:25:39 2027 GMT\n  hsts: false\ndomains:\n- domain: pound.one\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pound-one/security/pound-one-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Finance
- Calculator
- Inflation
---
