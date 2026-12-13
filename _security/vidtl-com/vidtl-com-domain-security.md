---
api_specs:
- filename: vidtl-com-openapi-generated.yml
  format: yaml
  label: VidTL API
  slug: vidtl-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidtl-com/openapi/_ae-authored/vidtl-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vidtl.com
  spf: true
hosts:
- cert_expires: Jan 31 23:51:36 2027 GMT
  host: vidtl.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VidTL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VidTL, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VidTL
provider_slug: vidtl-com
slug: vidtl-com-domain-security
source_filename: vidtl-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vidtl.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:51:36 2027 GMT\n  hsts: false\ndomains:\n- domain: vidtl.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vidtl-com/security/vidtl-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Video Editing
- Artificial Intelligence
- Software-as-a-Service
- Free Tier
---
