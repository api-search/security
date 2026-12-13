---
api_specs:
- filename: ployz-dev-openapi-generated.yml
  format: yaml
  label: Ployz API
  slug: ployz-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ployz-dev/openapi/_ae-authored/ployz-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: ployz.dev
  spf: true
hosts:
- cert_expires: Feb 15 20:45:27 2027 GMT
  host: ployz.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ployz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ployz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ployz
provider_slug: ployz-dev
slug: ployz-dev-domain-security
source_filename: ployz-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ployz.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:45:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ployz.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ployz-dev/security/ployz-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Platform
- Self-Hosted
- Deployment
- DevOps
- Open Source
---
