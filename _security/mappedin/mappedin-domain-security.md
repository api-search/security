---
api_specs:
- filename: mappedin-openapi-generated.yml
  format: yaml
  label: Mappedin API
  slug: mappedin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mappedin/openapi/_ae-authored/mappedin-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: mappedin.com
  spf: true
hosts:
- cert_expires: Feb 23 07:43:59 2027 GMT
  host: www.mappedin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mappedin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mappedin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mappedin
provider_slug: mappedin
slug: mappedin-domain-security
source_filename: mappedin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mappedin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:43:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mappedin.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mappedin/security/mappedin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Indoor Mapping
- Wayfinding
- Venue Management
- Security
- Analytics
- Leasing
- Parking
- SDK
---
