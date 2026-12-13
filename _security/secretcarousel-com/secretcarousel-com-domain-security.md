---
api_specs:
- filename: secretcarousel-com-openapi-generated.yml
  format: yaml
  label: SecretCarousel API
  slug: secretcarousel-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secretcarousel-com/openapi/_ae-authored/secretcarousel-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: secretcarousel.com
  spf: true
hosts:
- cert_expires: Feb 21 08:06:40 2027 GMT
  host: secretcarousel.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SecretCarousel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SecretCarousel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SecretCarousel
provider_slug: secretcarousel-com
slug: secretcarousel-com-domain-security
source_filename: secretcarousel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: secretcarousel.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 08:06:40 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: secretcarousel.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secretcarousel-com/security/secretcarousel-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agent-first
- Zero Knowledge
- Credential Rotation
- Audit Trail
- Software-as-a-Service
---
