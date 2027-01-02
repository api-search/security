---
api_specs:
- filename: exascale-build-ai-infrastructure-api-openapi.yml
  format: yaml
  label: Exascale Build Ai Infrastructure API
  slug: exascale-build-ai-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exascale-build/openapi/exascale-build-ai-infrastructure-api-openapi.yml
- filename: exascale-build-capabilities-api-openapi.yml
  format: yaml
  label: Exascale Build Capabilities API
  slug: exascale-build-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exascale-build/openapi/exascale-build-capabilities-api-openapi.yml
- filename: exascale-build-evidence-api-openapi.yml
  format: yaml
  label: Exascale Build Evidence API
  slug: exascale-build-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exascale-build/openapi/exascale-build-evidence-api-openapi.yml
- filename: exascale-build-health-api-openapi.yml
  format: yaml
  label: Exascale Build Health API
  slug: exascale-build-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exascale-build/openapi/exascale-build-health-api-openapi.yml
- filename: exascale-build-natural-gas-api-openapi.yml
  format: yaml
  label: Exascale Build Natural Gas API
  slug: exascale-build-natural-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exascale-build/openapi/exascale-build-natural-gas-api-openapi.yml
- filename: exascale-build-power-api-openapi.yml
  format: yaml
  label: Exascale Build Power API
  slug: exascale-build-power-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exascale-build/openapi/exascale-build-power-api-openapi.yml
- filename: exascale-build-robotics-api-openapi.yml
  format: yaml
  label: Exascale Build Robotics API
  slug: exascale-build-robotics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exascale-build/openapi/exascale-build-robotics-api-openapi.yml
- filename: exascale-build-space-api-openapi.yml
  format: yaml
  label: Exascale Build Space API
  slug: exascale-build-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exascale-build/openapi/exascale-build-space-api-openapi.yml
- filename: exascale-build-webhooks-api-openapi.yml
  format: yaml
  label: Exascale Build Webhooks API
  slug: exascale-build-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exascale-build/openapi/exascale-build-webhooks-api-openapi.yml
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
  domain: exascale.build
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar  3 08:23:24 2027 GMT
  host: exascale.build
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
- cert_expires: Mar  5 05:59:54 2027 GMT
  host: api.exascale.build
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Exascale Build Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exascale Build, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Exascale Build
provider_slug: exascale-build
slug: exascale-build-domain-security
source_filename: exascale-build-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exascale.build\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 08:23:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.exascale.build\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 05:59:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: exascale.build\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exascale-build/security/exascale-build-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Data
- Analytics
- Economy
- Company
---
