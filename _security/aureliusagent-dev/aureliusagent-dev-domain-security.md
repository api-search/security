---
api_specs:
- filename: aureliusagent-dev-ai-generation-api-openapi.yml
  format: yaml
  label: WunderCorp AI Generation API
  slug: aureliusagent-dev-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aureliusagent-dev/openapi/aureliusagent-dev-ai-generation-api-openapi.yml
- filename: aureliusagent-dev-app-planning-api-openapi.yml
  format: yaml
  label: WunderCorp App Planning API
  slug: aureliusagent-dev-app-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aureliusagent-dev/openapi/aureliusagent-dev-app-planning-api-openapi.yml
- filename: aureliusagent-dev-builderstudio-api-openapi.yml
  format: yaml
  label: WunderCorp Builder Studio API
  slug: aureliusagent-dev-builderstudio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aureliusagent-dev/openapi/aureliusagent-dev-builderstudio-api-openapi.yml
- filename: aureliusagent-dev-capacity-api-openapi.yml
  format: yaml
  label: WunderCorp Capacity API
  slug: aureliusagent-dev-capacity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aureliusagent-dev/openapi/aureliusagent-dev-capacity-api-openapi.yml
- filename: aureliusagent-dev-commerce-api-openapi.yml
  format: yaml
  label: WunderCorp Commerce API
  slug: aureliusagent-dev-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aureliusagent-dev/openapi/aureliusagent-dev-commerce-api-openapi.yml
- filename: aureliusagent-dev-inference-gateway-api-openapi.yml
  format: yaml
  label: WunderCorp Inference Gateway API
  slug: aureliusagent-dev-inference-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aureliusagent-dev/openapi/aureliusagent-dev-inference-gateway-api-openapi.yml
- filename: aureliusagent-dev-machine-payments-api-openapi.yml
  format: yaml
  label: WunderCorp Machine Payments API
  slug: aureliusagent-dev-machine-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aureliusagent-dev/openapi/aureliusagent-dev-machine-payments-api-openapi.yml
- filename: aureliusagent-dev-mpp-api-openapi.yml
  format: yaml
  label: WunderCorp Mpp API
  slug: aureliusagent-dev-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aureliusagent-dev/openapi/aureliusagent-dev-mpp-api-openapi.yml
- filename: aureliusagent-dev-openmodel-pricing-api-openapi.yml
  format: yaml
  label: WunderCorp OpenModel Pricing API
  slug: aureliusagent-dev-openmodel-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aureliusagent-dev/openapi/aureliusagent-dev-openmodel-pricing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aureliusagent.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openmodel.sh
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 22 06:31:09 2027 GMT
  host: aureliusagent.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: rpc.aureliusagent.dev
  https: false
  https_record:
    present: false
- host: mpp.openmodel.sh
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WunderCorp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WunderCorp, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: WunderCorp
provider_slug: aureliusagent-dev
slug: aureliusagent-dev-domain-security
source_filename: aureliusagent-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aureliusagent.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 06:31:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rpc.aureliusagent.dev\n  https_record:\n    present: false\n  https: false\n- host: mpp.openmodel.sh\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: aureliusagent.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: openmodel.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/aureliusagent-dev/security/aureliusagent-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Agents
- A2A
- Machine Payments
- MPP
- HTTP 402
- Artificial Intelligence
- Inference Gateway
- Code Generation
- Developer Tools
- Compute Capacity
- Orchestration
---
