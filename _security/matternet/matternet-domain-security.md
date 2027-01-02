---
api_specs:
- filename: matternet-openapi.yml
  format: yaml
  label: Matternet Cloud Software Platform
  slug: matternet-cloud-platform
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matternet/openapi/_original/matternet-openapi.yml
- filename: matternet-openapi.yml
  format: yaml
  label: Matternet Logistics Integration
  slug: matternet-logistics-integration
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matternet/openapi/_original/matternet-openapi.yml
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
  domain: matternet.com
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
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Jan 20 07:52:46 2027 GMT
  host: www.matternet.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Matternet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Matternet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Matternet
provider_slug: matternet
slug: matternet-domain-security
source_filename: matternet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.matternet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 07:52:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: matternet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/matternet/security/matternet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Drone Delivery
- Logistics
- Healthcare
- Autonomous
- UAS
- Telemetry
---
