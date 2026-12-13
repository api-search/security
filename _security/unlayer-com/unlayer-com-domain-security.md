---
api_specs:
- filename: unlayer-com-openapi-generated.yml
  format: yaml
  label: Unlayer API
  slug: unlayer-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlayer-com/openapi/_ae-authored/unlayer-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: unlayer.com
  spf: true
hosts:
- cert_expires: Feb 23 07:16:25 2027 GMT
  host: unlayer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Unlayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unlayer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Unlayer
provider_slug: unlayer-com
slug: unlayer-com-domain-security
source_filename: unlayer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unlayer.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:16:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: unlayer.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unlayer-com/security/unlayer-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Content Creation
- No-Code
- Software-as-a-Service
---
