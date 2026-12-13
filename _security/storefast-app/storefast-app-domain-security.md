---
api_specs:
- filename: storefast-app-openapi-generated.yml
  format: yaml
  label: StoreFast API
  slug: storefast-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storefast-app/openapi/_ae-authored/storefast-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: storefast.app
  spf: true
hosts:
- cert_expires: Jan  7 00:21:53 2027 GMT
  host: storefast.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StoreFast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StoreFast, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: StoreFast
provider_slug: storefast-app
slug: storefast-app-domain-security
source_filename: storefast-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: storefast.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 00:21:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: storefast.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/storefast-app/security/storefast-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- App Management
- Microsoft Store
- Mac App Store
- Developer Tools
---
