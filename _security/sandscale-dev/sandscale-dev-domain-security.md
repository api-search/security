---
api_specs:
- filename: sandscale-dev-openapi-generated.yml
  format: yaml
  label: Sandscale API
  slug: sandscale-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandscale-dev/openapi/_ae-authored/sandscale-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: sandscale.dev
  spf: true
hosts:
- cert_expires: Feb 14 18:37:35 2027 GMT
  host: sandscale.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  3 00:50:42 2027 GMT
  host: api.sandscale.dev
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sandscale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sandscale, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sandscale
provider_slug: sandscale-dev
slug: sandscale-dev-domain-security
source_filename: sandscale-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sandscale.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:37:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sandscale.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 00:50:42 2027 GMT\n  hsts: null\ndomains:\n- domain: sandscale.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sandscale-dev/security/sandscale-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Sandbox
- Compute
- MicroVM
- Cloud
---
