---
api_specs:
- filename: sourcemedium-com-openapi-generated.yml
  format: yaml
  label: SourceMedium API
  slug: sourcemedium-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcemedium-com/openapi/_ae-authored/sourcemedium-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sourcemedium.com
  spf: true
hosts:
- cert_expires: Jan  6 05:20:44 2027 GMT
  host: sourcemedium.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SourceMedium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SourceMedium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SourceMedium
provider_slug: sourcemedium-com
slug: sourcemedium-com-domain-security
source_filename: sourcemedium-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sourcemedium.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 05:20:44 2027 GMT\n  hsts: false\ndomains:\n- domain: sourcemedium.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sourcemedium-com/security/sourcemedium-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data
- Artificial Intelligence
- Integration
- Analytics
- Platform
- Company
---
