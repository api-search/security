---
api_specs:
- filename: ripples-sh-openapi-generated.yml
  format: yaml
  label: Ripples Metrics API
  slug: ripples-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripples-sh/openapi/_ae-authored/ripples-sh-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: ripples.sh
  spf: true
hosts:
- cert_expires: Feb 20 05:07:32 2027 GMT
  host: ripples.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ripples Metrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ripples Metrics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ripples Metrics
provider_slug: ripples-sh
slug: ripples-sh-domain-security
source_filename: ripples-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ripples.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 05:07:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ripples.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ripples-sh/security/ripples-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Analytics
- Software-as-a-Service
- Founders
- Dashboards
---
