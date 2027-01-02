---
api_specs:
- filename: taranis-openapi.yml
  format: yaml
  label: Taranis Crop Intelligence
  slug: taranis-crop-intelligence
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taranis/openapi/_original/taranis-openapi.yml
- filename: taranis-openapi.yml
  format: yaml
  label: Taranis Imagery and Insights
  slug: taranis-imagery-insights
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taranis/openapi/_original/taranis-openapi.yml
- filename: taranis-openapi.yml
  format: yaml
  label: Taranis Ag Assistant
  slug: taranis-ag-assistant
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taranis/openapi/_original/taranis-openapi.yml
- filename: taranis-openapi.yml
  format: yaml
  label: Taranis Platform Integrations
  slug: taranis-platform-integrations
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taranis/openapi/_original/taranis-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: taranis.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Feb 14 20:42:19 2027 GMT
  host: www.taranis.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 01:13:02 2027 GMT
  host: go.taranis.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Taranis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taranis, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Taranis
provider_slug: taranis
slug: taranis-domain-security
source_filename: taranis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.taranis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:42:19 2027 GMT\n  hsts: false\n- host: go.taranis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:13:02 2027 GMT\n  hsts: false\ndomains:\n- domain: taranis.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taranis/security/taranis-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Agriculture
- AgTech
- Crop Intelligence
- Computer Vision
- Aerial Scouting
- Precision Agriculture
---
