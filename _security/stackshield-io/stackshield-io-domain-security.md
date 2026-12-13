---
api_specs:
- filename: stackshield-io-openapi-generated.yml
  format: yaml
  label: StackShield API
  slug: stackshield-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackshield-io/openapi/_ae-authored/stackshield-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: stackshield.io
  spf: false
hosts:
- cert_expires: Jan 11 12:29:58 2027 GMT
  host: stackshield.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StackShield Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StackShield, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: StackShield
provider_slug: stackshield-io
slug: stackshield-io-domain-security
source_filename: stackshield-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stackshield.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 12:29:58 2027 GMT\n  hsts: false\ndomains:\n- domain: stackshield.io\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stackshield-io/security/stackshield-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Security
- Laravel
- Monitoring
- Software-as-a-Service
---
