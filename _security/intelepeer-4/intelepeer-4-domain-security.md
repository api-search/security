---
api_specs:
- filename: intelepeer-4-openapi-generated.yml
  format: yaml
  label: IntelePeer API
  slug: intelepeer-4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelepeer-4/openapi/_ae-authored/intelepeer-4-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: intelepeer.ai
  spf: true
hosts:
- cert_expires: Jan 11 17:01:12 2027 GMT
  host: intelepeer.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IntelePeer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IntelePeer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: IntelePeer
provider_slug: intelepeer-4
slug: intelepeer-4-domain-security
source_filename: intelepeer-4-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: intelepeer.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 17:01:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: intelepeer.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intelepeer-4/security/intelepeer-4-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Communications
- Cloud
- Enterprise
---
