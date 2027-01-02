---
api_specs:
- filename: rebolt-api-keys-api-openapi.yml
  format: yaml
  label: Rebolt API Keys API
  slug: rebolt-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-api-keys-api-openapi.yml
- filename: rebolt-attachments-api-openapi.yml
  format: yaml
  label: Rebolt Attachments API
  slug: rebolt-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-attachments-api-openapi.yml
- filename: rebolt-conversations-api-openapi.yml
  format: yaml
  label: Rebolt Conversations API
  slug: rebolt-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-conversations-api-openapi.yml
- filename: rebolt-deployments-api-openapi.yml
  format: yaml
  label: Rebolt Deployments API
  slug: rebolt-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-deployments-api-openapi.yml
- filename: rebolt-health-api-openapi.yml
  format: yaml
  label: Rebolt Health API
  slug: rebolt-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-health-api-openapi.yml
- filename: rebolt-integration-credentials-api-openapi.yml
  format: yaml
  label: Rebolt Integration Credentials API
  slug: rebolt-integration-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-integration-credentials-api-openapi.yml
- filename: rebolt-integration-providers-api-openapi.yml
  format: yaml
  label: Rebolt Integration Providers API
  slug: rebolt-integration-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-integration-providers-api-openapi.yml
- filename: rebolt-llm-proxy-api-openapi.yml
  format: yaml
  label: Rebolt LLM Proxy API
  slug: rebolt-llm-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-llm-proxy-api-openapi.yml
- filename: rebolt-project-databases-api-openapi.yml
  format: yaml
  label: Rebolt Project Databases API
  slug: rebolt-project-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-project-databases-api-openapi.yml
- filename: rebolt-projects-api-openapi.yml
  format: yaml
  label: Rebolt Projects API
  slug: rebolt-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-projects-api-openapi.yml
- filename: rebolt-sdk-api-openapi.yml
  format: yaml
  label: Rebolt SDK API
  slug: rebolt-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-sdk-api-openapi.yml
- filename: rebolt-versions-api-openapi.yml
  format: yaml
  label: Rebolt Versions API
  slug: rebolt-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-versions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rebolt.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Jan 31 16:35:37 2027 GMT
  host: rebolt.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rebolt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rebolt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rebolt
provider_slug: rebolt
slug: rebolt-domain-security
source_filename: rebolt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rebolt.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:35:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rebolt.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rebolt/security/rebolt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Agents
- Aviation
- Aircraft Maintenance
- MRO
- Enterprise Operations
---
