---
api_specs:
- filename: resilis-io-openapi-generated.yml
  format: yaml
  label: Resilis API
  slug: resilis-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resilis-io/openapi/_ae-authored/resilis-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: resilis.io
  spf: true
hosts:
- cert_expires: Jan 11 11:59:36 2027 GMT
  host: resilis.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Resilis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Resilis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Resilis
provider_slug: resilis-io
slug: resilis-io-domain-security
source_filename: resilis-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: resilis.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 11:59:36 2027 GMT\n  hsts: false\ndomains:\n- domain: resilis.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resilis-io/security/resilis-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Hosting
- Artificial Intelligence
- Cloud
- Developers
---
