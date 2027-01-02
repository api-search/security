---
api_specs:
- filename: hathora-appsv2-api-openapi.yml
  format: yaml
  label: Hathora AppsV2 API
  slug: hathora-appsv2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-appsv2-api-openapi.yml
- filename: hathora-authv1-api-openapi.yml
  format: yaml
  label: Hathora AuthV1 API
  slug: hathora-authv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-authv1-api-openapi.yml
- filename: hathora-billingv1-api-openapi.yml
  format: yaml
  label: Hathora BillingV1 API
  slug: hathora-billingv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-billingv1-api-openapi.yml
- filename: hathora-buildsv3-api-openapi.yml
  format: yaml
  label: Hathora BuildsV3 API
  slug: hathora-buildsv3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-buildsv3-api-openapi.yml
- filename: hathora-deploymentsv3-api-openapi.yml
  format: yaml
  label: Hathora DeploymentsV3 API
  slug: hathora-deploymentsv3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-deploymentsv3-api-openapi.yml
- filename: hathora-discoveryv2-api-openapi.yml
  format: yaml
  label: Hathora DiscoveryV2 API
  slug: hathora-discoveryv2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-discoveryv2-api-openapi.yml
- filename: hathora-logsv1-api-openapi.yml
  format: yaml
  label: Hathora LogsV1 API
  slug: hathora-logsv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-logsv1-api-openapi.yml
- filename: hathora-processesv3-api-openapi.yml
  format: yaml
  label: Hathora ProcessesV3 API
  slug: hathora-processesv3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-processesv3-api-openapi.yml
- filename: hathora-roomsv2-api-openapi.yml
  format: yaml
  label: Hathora RoomsV2 API
  slug: hathora-roomsv2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-roomsv2-api-openapi.yml
- filename: hathora-tokensv1-api-openapi.yml
  format: yaml
  label: Hathora TokensV1 API
  slug: hathora-tokensv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-tokensv1-api-openapi.yml
- filename: hathora-metrics-v1-api-openapi.yml
  format: yaml
  label: Hathora Metrics V1 API
  slug: hathora-metrics-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hathora/openapi/hathora-metrics-v1-api-openapi.yml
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
  domain: hathora.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 04:33:28 2027 GMT
  host: hathora.dev
  hsts: true
  hsts_max_age: 31536000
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
- host: api.hathora.dev
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hathora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hathora, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hathora
provider_slug: hathora
slug: hathora-domain-security
source_filename: hathora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hathora.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:33:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hathora.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: hathora.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hathora/security/hathora-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Game Servers
- Multiplayer
- Compute
- Hosting
- Orchestration
---
