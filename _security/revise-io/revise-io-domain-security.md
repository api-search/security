---
api_specs:
- filename: revise-io-openapi-generated.yml
  format: yaml
  label: Revise API
  slug: revise-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revise-io/openapi/_ae-authored/revise-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: revise.io
  spf: true
hosts:
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: revise.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Revise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revise, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Revise
provider_slug: revise-io
slug: revise-io-domain-security
source_filename: revise-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: revise.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: revise.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revise-io/security/revise-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Document-Editor
- Collaboration
- Privacy
---
