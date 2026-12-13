---
api_specs:
- filename: stashbase-dev-openapi-generated.yml
  format: yaml
  label: Stashbase API
  slug: stashbase-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashbase-dev/openapi/_ae-authored/stashbase-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: stashbase.dev
  spf: true
hosts:
- cert_expires: Jan 22 21:13:06 2027 GMT
  host: stashbase.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stashbase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stashbase, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stashbase
provider_slug: stashbase-dev
slug: stashbase-dev-domain-security
source_filename: stashbase-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stashbase.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 21:13:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: stashbase.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stashbase-dev/security/stashbase-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Platform
- Security
- Automation
- Artificial Intelligence
- Sandbox
---
