---
api_specs:
- filename: agenthealthmonitor-xyz-admin-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Admin API
  slug: agenthealthmonitor-xyz-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-admin-api-openapi.yml
- filename: agenthealthmonitor-xyz-alerts-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Alerts API
  slug: agenthealthmonitor-xyz-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-alerts-api-openapi.yml
- filename: agenthealthmonitor-xyz-billing-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Billing API
  slug: agenthealthmonitor-xyz-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-billing-api-openapi.yml
- filename: agenthealthmonitor-xyz-coupon-access-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Coupon Access API
  slug: agenthealthmonitor-xyz-coupon-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-coupon-access-api-openapi.yml
- filename: agenthealthmonitor-xyz-discovery-info-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Discovery & Info API
  slug: agenthealthmonitor-xyz-discovery-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-discovery-info-api-openapi.yml
- filename: agenthealthmonitor-xyz-health-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Health API
  slug: agenthealthmonitor-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-health-api-openapi.yml
- filename: agenthealthmonitor-xyz-health-hygiene-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Health & Hygiene API
  slug: agenthealthmonitor-xyz-health-hygiene-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-health-hygiene-api-openapi.yml
- filename: agenthealthmonitor-xyz-optimization-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Optimization API
  slug: agenthealthmonitor-xyz-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-optimization-api-openapi.yml
- filename: agenthealthmonitor-xyz-outputs-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Outputs API
  slug: agenthealthmonitor-xyz-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-outputs-api-openapi.yml
- filename: agenthealthmonitor-xyz-protection-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Protection API
  slug: agenthealthmonitor-xyz-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-protection-api-openapi.yml
- filename: agenthealthmonitor-xyz-scoring-risk-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Scoring & Risk API
  slug: agenthealthmonitor-xyz-scoring-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-scoring-risk-api-openapi.yml
- filename: agenthealthmonitor-xyz-specs-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Specs API
  slug: agenthealthmonitor-xyz-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-specs-api-openapi.yml
- filename: agenthealthmonitor-xyz-utility-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Utility API
  slug: agenthealthmonitor-xyz-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-utility-api-openapi.yml
- filename: agenthealthmonitor-xyz-verdicts-api-openapi.yml
  format: yaml
  label: Agent Health Monitor Verdicts API
  slug: agenthealthmonitor-xyz-verdicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthealthmonitor-xyz/openapi/agenthealthmonitor-xyz-verdicts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agenthealthmonitor.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 18 11:57:52 2027 GMT
  host: agenthealthmonitor.xyz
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
- cert_expires: Jan 18 11:57:52 2027 GMT
  host: docs.agenthealthmonitor.xyz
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
- cert_expires: Jan 18 11:57:52 2027 GMT
  host: verify.agenthealthmonitor.xyz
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
name: Agent Health Monitor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Health Monitor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Agent Health Monitor
provider_slug: agenthealthmonitor-xyz
slug: agenthealthmonitor-xyz-domain-security
source_filename: agenthealthmonitor-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agenthealthmonitor.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 11:57:52 2027 GMT\n  hsts: false\n- host: docs.agenthealthmonitor.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 11:57:52 2027 GMT\n  hsts: false\n- host: verify.agenthealthmonitor.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 11:57:52 2027 GMT\n  hsts: null\ndomains:\n- domain: agenthealthmonitor.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agenthealthmonitor-xyz/security/agenthealthmonitor-xyz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agents
- Agent Trust
- Risk Scoring
- Wallet Intelligence
- Blockchain
- Base
- x402
- Agentic Commerce
- Monitoring
- Webhook
- Web3
- Verifiable Credentials
- Developer Tools
- Agent-Native
- A2A
---
