---
api_specs:
- filename: semantichub-app-openapi-generated.yml
  format: yaml
  label: SemanticHub API
  slug: semantichub-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantichub-app/openapi/_ae-authored/semantichub-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: semantichub.app
  spf: true
hosts:
- cert_expires: Jan 20 16:30:12 2027 GMT
  host: semantichub.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SemanticHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SemanticHub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SemanticHub
provider_slug: semantichub-app
slug: semantichub-app-domain-security
source_filename: semantichub-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: semantichub.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:30:12 2027 GMT\n  hsts: false\ndomains:\n- domain: semantichub.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/semantichub-app/security/semantichub-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Content Curation
- Media Monitoring
- Artificial Intelligence
- Software-as-a-Service
---
