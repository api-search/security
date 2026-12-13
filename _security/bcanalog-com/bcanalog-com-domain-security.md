---
api_specs:
- filename: bcanalog-com-openapi-generated.yml
  format: yaml
  label: Blue Cheetah API
  slug: bcanalog-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bcanalog-com/openapi/_ae-authored/bcanalog-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: bcanalog.com
  spf: true
hosts:
- cert_expires: Jan 25 21:20:40 2027 GMT
  host: www.bcanalog.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Blue Cheetah Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blue Cheetah, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Blue Cheetah
provider_slug: bcanalog-com
slug: bcanalog-com-domain-security
source_filename: bcanalog-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bcanalog.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:20:40 2027 GMT\n  hsts: null\ndomains:\n- domain: bcanalog.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bcanalog-com/security/bcanalog-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Analog
- Signal Processing
- Data Converters
- ASIC
---
