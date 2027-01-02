---
api_specs:
- filename: aiactradar-com-events-api-openapi.yml
  format: yaml
  label: AI Act Radar Events API
  slug: aiactradar-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiactradar-com/openapi/aiactradar-com-events-api-openapi.yml
- filename: aiactradar-com-health-api-openapi.yml
  format: yaml
  label: AI Act Radar Health API
  slug: aiactradar-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiactradar-com/openapi/aiactradar-com-health-api-openapi.yml
- filename: aiactradar-com-sources-api-openapi.yml
  format: yaml
  label: AI Act Radar Sources API
  slug: aiactradar-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiactradar-com/openapi/aiactradar-com-sources-api-openapi.yml
- filename: aiactradar-com-topics-api-openapi.yml
  format: yaml
  label: AI Act Radar Topics API
  slug: aiactradar-com-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiactradar-com/openapi/aiactradar-com-topics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aiactradar.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 11:51:59 2027 GMT
  host: aiactradar.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 14:02:14 2027 GMT
  host: docs.aiactradar.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 21 02:04:22 2027 GMT
  host: api.aiactradar.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AI Act Radar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Act Radar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AI Act Radar
provider_slug: aiactradar-com
slug: aiactradar-com-domain-security
source_filename: aiactradar-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aiactradar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 11:51:59 2027 GMT\n  hsts: false\n- host: docs.aiactradar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:02:14 2027 GMT\n  hsts: false\n- host: api.aiactradar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 02:04:22 2027 GMT\n  hsts: null\ndomains:\n- domain: aiactradar.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aiactradar-com/security/aiactradar-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Regulations
- EU
- Webhook
- Compliance
---
