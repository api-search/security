---
api_specs:
- filename: flextock-openapi-generated.yml
  format: yaml
  label: Flextock API
  slug: flextock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flextock/openapi/_ae-authored/flextock-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: flextock.com
  spf: true
hosts:
- cert_expires: Mar  4 03:27:52 2027 GMT
  host: www.flextock.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flextock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flextock, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Flextock
provider_slug: flextock
slug: flextock-domain-security
source_filename: flextock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flextock.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:27:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flextock.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flextock/security/flextock-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fulfilment
- Logistics
- Middle East
- Africa
---
