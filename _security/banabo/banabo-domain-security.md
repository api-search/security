---
api_specs:
- filename: banabo-openapi-generated.yml
  format: yaml
  label: Banabo API
  slug: banabo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banabo/openapi/_ae-authored/banabo-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: banabo.io
  spf: true
hosts:
- cert_expires: Feb 15 06:44:53 2027 GMT
  host: www.banabo.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Banabo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Banabo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Banabo
provider_slug: banabo
slug: banabo-domain-security
source_filename: banabo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.banabo.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:44:53 2027 GMT\n  hsts: false\ndomains:\n- domain: banabo.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/banabo/security/banabo-domain-security.yml
summary_line: TLSv1.3
tags:
- Content Analytics
- Creator Payments
---
