---
api_specs:
- filename: intelliliving-kr-api-openapi.json
  format: json
  label: A2A Paid Gateway Api API
  slug: a2a-paid-gateway-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelliliving-kr/openapi/_original/intelliliving-kr-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: intelliliving.kr
  spf: true
hosts:
- cert_expires: Feb 21 03:14:43 2027 GMT
  host: a2a.intelliliving.kr
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: A2A Paid Gateway (IntelliCore) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A2A Paid Gateway (IntelliCore), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: A2A Paid Gateway (IntelliCore)
provider_slug: intelliliving-kr
slug: intelliliving-kr-domain-security
source_filename: intelliliving-kr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: a2a.intelliliving.kr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 03:14:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: intelliliving.kr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intelliliving-kr/security/intelliliving-kr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Gateways
- Metered
- Agents
---
