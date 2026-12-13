---
api_specs:
- filename: goco-io-openapi-generated.yml
  format: yaml
  label: GoCo.io API
  slug: goco-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goco-io/openapi/_ae-authored/goco-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: goco.io
  spf: true
hosts:
- cert_expires: Feb 21 20:09:21 2027 GMT
  host: www.goco.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GoCo.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoCo.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GoCo.io
provider_slug: goco-io
slug: goco-io-domain-security
source_filename: goco-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.goco.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 20:09:21 2027 GMT\n  hsts: false\ndomains:\n- domain: goco.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goco-io/security/goco-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Human Resources
- Payroll
- Benefits
- Workforce Management
- Intuit
---
