---
api_specs:
- filename: inconvo-openapi-generated.yml
  format: yaml
  label: Inconvo API
  slug: inconvo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inconvo/openapi/_ae-authored/inconvo-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: inconvo.com
  spf: false
hosts:
- cert_expires: May 28 12:59:54 2027 GMT
  host: inconvo.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Inconvo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inconvo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Inconvo
provider_slug: inconvo
slug: inconvo-domain-security
source_filename: inconvo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inconvo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 12:59:54 2027 GMT\n  hsts: false\ndomains:\n- domain: inconvo.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inconvo/security/inconvo-domain-security.yml
summary_line: TLSv1.3
tags:
- Data
- Platform
- Developer Tools
- Integration
---
