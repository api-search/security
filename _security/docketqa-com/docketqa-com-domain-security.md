---
api_specs:
- filename: docketqa-com-openapi-generated.yml
  format: yaml
  label: Docket API
  slug: docketqa-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docketqa-com/openapi/_ae-authored/docketqa-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: docketqa.com
  spf: true
hosts:
- cert_expires: Feb  3 10:27:42 2027 GMT
  host: www.docketqa.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 21 09:51:47 2027 GMT
  host: docs.docketqa.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  8 19:02:16 2027 GMT
  host: api.docketqa.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Docket Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Docket, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Docket
provider_slug: docketqa-com
slug: docketqa-com-domain-security
source_filename: docketqa-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.docketqa.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 10:27:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.docketqa.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 09:51:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.docketqa.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:02:16 2027 GMT\n  hsts: null\ndomains:\n- domain: docketqa.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docketqa-com/security/docketqa-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- QA Testing
- Test Automation
- End-to-End Testing
- Artificial Intelligence
- Mobile Testing
- Continuous Integration
- Developer Tools
---
