---
api_specs:
- filename: flox-openapi-generated.yml
  format: yaml
  label: Flox API
  slug: flox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flox/openapi/_ae-authored/flox-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: flox.dev
  spf: true
hosts:
- cert_expires: Jan 12 13:53:48 2027 GMT
  host: flox.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flox, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Flox
provider_slug: flox
slug: flox-domain-security
source_filename: flox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flox.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 13:53:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flox.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flox/security/flox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Developer Tools
- Reproducible Environments
- Open Source
- CI/CD
---
