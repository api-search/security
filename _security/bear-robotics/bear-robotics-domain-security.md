---
api_specs:
- filename: bear-robotics-carti-api-openapi.yml
  format: yaml
  label: Bear Robotics Carti API
  slug: bear-robotics-carti-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bear-robotics/openapi/bear-robotics-carti-api-openapi.yml
- filename: bear-robotics-fleet-management-api-openapi.yml
  format: yaml
  label: Bear Robotics Fleet Management API
  slug: bear-robotics-fleet-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bear-robotics/openapi/bear-robotics-fleet-management-api-openapi.yml
- filename: bear-robotics-localization-navigation-api-openapi.yml
  format: yaml
  label: Bear Robotics Localization & Navigation API
  slug: bear-robotics-localization-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bear-robotics/openapi/bear-robotics-localization-navigation-api-openapi.yml
- filename: bear-robotics-locations-maps-api-openapi.yml
  format: yaml
  label: Bear Robotics Locations & Maps API
  slug: bear-robotics-locations-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bear-robotics/openapi/bear-robotics-locations-maps-api-openapi.yml
- filename: bear-robotics-mission-api-openapi.yml
  format: yaml
  label: Bear Robotics Mission API
  slug: bear-robotics-mission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bear-robotics/openapi/bear-robotics-mission-api-openapi.yml
- filename: bear-robotics-robot-status-api-openapi.yml
  format: yaml
  label: Bear Robotics Robot Status API
  slug: bear-robotics-robot-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bear-robotics/openapi/bear-robotics-robot-status-api-openapi.yml
- filename: bear-robotics-robot-system-api-openapi.yml
  format: yaml
  label: Bear Robotics Robot System API
  slug: bear-robotics-robot-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bear-robotics/openapi/bear-robotics-robot-system-api-openapi.yml
- filename: bear-robotics-servi-api-openapi.yml
  format: yaml
  label: Bear Robotics Servi API
  slug: bear-robotics-servi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bear-robotics/openapi/bear-robotics-servi-api-openapi.yml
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
  domain: bearrobotics.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
hosts:
- cert_expires: Mar 14 10:58:44 2027 GMT
  host: www.bearrobotics.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 07:52:16 2027 GMT
  host: base.api.bearrobotics.ai
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 10.10.127.2
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bear Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bear Robotics, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Bear Robotics
provider_slug: bear-robotics
slug: bear-robotics-domain-security
source_filename: bear-robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bearrobotics.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 10:58:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: base.api.bearrobotics.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 07:52:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: 10.10.127.2\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: bearrobotics.ai\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bear-robotics/security/bear-robotics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Robotics
- Autonomous Mobile Robots
- Fleet Management
- Hospitality
- Food Service
- Logistics
- gRPC
- Protobuf
- Webhook
- IoT
- Company
---
