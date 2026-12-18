---
api_specs:
- filename: eden-care-employers-api-openapi.yml
  format: yaml
  label: Eden Care Employers API
  slug: eden-care-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-care/openapi/eden-care-employers-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: edencaremedical.com
  spf: true
hosts:
- cert_expires: Feb 24 08:07:38 2027 GMT
  host: www.edencaremedical.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Eden Care Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eden Care, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Eden Care
provider_slug: eden-care
slug: eden-care-domain-security
source_filename: eden-care-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.edencaremedical.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:07:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: edencaremedical.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eden-care/security/eden-care-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health Insurance
- Healthcare
- Insurtech
- Employee Benefits
- Wellness
- Rwanda
- Africa
---
