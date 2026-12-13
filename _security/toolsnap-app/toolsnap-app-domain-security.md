---
api_specs:
- filename: toolsnap-app-paid-api-openapi.yml
  format: yaml
  label: ToolSnap Paid API
  slug: toolsnap-app-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsnap-app/openapi/toolsnap-app-paid-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: toolsnap.app
  spf: true
hosts:
- cert_expires: Jan 31 06:38:57 2027 GMT
  host: toolsnap.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ToolSnap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToolSnap, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ToolSnap
provider_slug: toolsnap-app
slug: toolsnap-app-domain-security
source_filename: toolsnap-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toolsnap.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 06:38:57 2027 GMT\n  hsts: false\ndomains:\n- domain: toolsnap.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toolsnap-app/security/toolsnap-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Calculators
- Converters
- Generators
- Utilities
---
