---
api_specs:
- filename: agrovision-com-openapi-generated.yml
  format: yaml
  label: AgroVision API
  slug: agrovision-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agrovision-com/openapi/_ae-authored/agrovision-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: agrovision.com
  spf: true
hosts:
- cert_expires: Jan 11 17:17:55 2027 GMT
  host: agrovision.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AgroVision Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgroVision, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: AgroVision
provider_slug: agrovision-com
slug: agrovision-com-domain-security
source_filename: agrovision-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agrovision.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 17:17:55 2027 GMT\n  hsts: false\ndomains:\n- domain: agrovision.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agrovision-com/security/agrovision-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Agriculture
- Software
- Data
- Farming
---
