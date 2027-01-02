---
api_specs:
- filename: triorb-collab-api-openapi.yml
  format: yaml
  label: TriOrb Collab API
  slug: triorb-collab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-collab-api-openapi.yml
- filename: triorb-control-api-openapi.yml
  format: yaml
  label: TriOrb Control API
  slug: triorb-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-control-api-openapi.yml
- filename: triorb-navigation-api-openapi.yml
  format: yaml
  label: TriOrb Navigation API
  slug: triorb-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-navigation-api-openapi.yml
- filename: triorb-status-api-openapi.yml
  format: yaml
  label: TriOrb Status API
  slug: triorb-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-status-api-openapi.yml
- filename: triorb-system-api-openapi.yml
  format: yaml
  label: TriOrb System API
  slug: triorb-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-system-api-openapi.yml
- filename: triorb-vslam-api-openapi.yml
  format: yaml
  label: TriOrb Vslam API
  slug: triorb-vslam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-vslam-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: triorb.co.jp
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Mar  6 21:03:14 2027 GMT
  host: triorb.co.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TriOrb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TriOrb, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TriOrb
provider_slug: triorb
slug: triorb-domain-security
source_filename: triorb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: triorb.co.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:03:14 2027 GMT\n  hsts: false\ndomains:\n- domain: triorb.co.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/triorb/security/triorb-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Robotics
- Autonomous Mobile Robots
- Omnidirectional Mobility
- Manufacturing
- Factory Automation
- ROS 2
- Physical AI
- Japan
---
