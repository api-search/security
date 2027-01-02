---
api_specs:
- filename: xipsign-com-openapi.yml
  format: yaml
  label: XipSign API
  slug: xipsign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipsign-com/openapi/xipsign-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: xipsign.com
  spf: false
hosts:
- cert_expires: Jun 29 16:46:51 2027 GMT
  host: xipsign.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: XipSign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XipSign, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: XipSign
provider_slug: xipsign-com
slug: xipsign-com-domain-security
source_filename: xipsign-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xipsign.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 16:46:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xipsign.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xipsign-com/security/xipsign-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Signature
- Documents
- Envelopes
- Webhook
---
