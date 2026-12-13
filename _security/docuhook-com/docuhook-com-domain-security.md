---
api_specs:
- filename: docuhook-com-openapi-generated.yml
  format: yaml
  label: DocuHook API
  slug: docuhook-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docuhook-com/openapi/_ae-authored/docuhook-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: docuhook.com
  spf: true
hosts:
- cert_expires: Jan 14 06:04:36 2027 GMT
  host: docuhook.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DocuHook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DocuHook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DocuHook
provider_slug: docuhook-com
slug: docuhook-com-domain-security
source_filename: docuhook-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docuhook.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 06:04:36 2027 GMT\n  hsts: false\ndomains:\n- domain: docuhook.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docuhook-com/security/docuhook-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Webhook
- PDF
- Integration
---
