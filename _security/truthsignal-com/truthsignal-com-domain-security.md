---
api_specs:
- filename: truthsignal-com-openapi-generated.yml
  format: yaml
  label: Truth Signal API
  slug: truthsignal-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truthsignal-com/openapi/_ae-authored/truthsignal-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: truthsignal.com
  spf: true
hosts:
- cert_expires: Feb 24 11:19:25 2027 GMT
  host: truthsignal.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Truth Signal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Truth Signal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Truth Signal
provider_slug: truthsignal-com
slug: truthsignal-com-domain-security
source_filename: truthsignal-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: truthsignal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:19:25 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: truthsignal.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truthsignal-com/security/truthsignal-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Credibility
- Business
- Data
---
