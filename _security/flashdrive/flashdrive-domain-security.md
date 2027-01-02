---
api_specs:
- filename: flashdrive-openapi-generated.yml
  format: yaml
  label: FlashDrive API
  slug: flashdrive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdrive/openapi/_ae-authored/flashdrive-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: flashdrive.com
  spf: true
hosts:
- cert_expires: Feb 27 13:21:22 2027 GMT
  host: flashdrive.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FlashDrive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlashDrive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: FlashDrive
provider_slug: flashdrive
slug: flashdrive-domain-security
source_filename: flashdrive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flashdrive.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:21:22 2027 GMT\n  hsts: false\ndomains:\n- domain: flashdrive.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flashdrive/security/flashdrive-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Storage
- Artificial Intelligence
- Collaboration
- Real-Time
---
