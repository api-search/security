---
api_specs:
- filename: trymimetic-com-openapi-generated.yml
  format: yaml
  label: Mimetic API
  slug: trymimetic-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymimetic-com/openapi/_ae-authored/trymimetic-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: trymimetic.com
  spf: true
hosts:
- cert_expires: Jan  6 08:06:05 2027 GMT
  host: trymimetic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mimetic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mimetic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mimetic
provider_slug: trymimetic-com
slug: trymimetic-com-domain-security
source_filename: trymimetic-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trymimetic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 08:06:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trymimetic.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trymimetic-com/security/trymimetic-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- E-Commerce
- Monitoring
- Analytics
- Growth
---
