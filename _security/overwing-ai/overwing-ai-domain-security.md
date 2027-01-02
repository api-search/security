---
api_specs:
- filename: overwing-ai-account-api-openapi.yml
  format: yaml
  label: Overwing Account API
  slug: overwing-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-account-api-openapi.yml
- filename: overwing-ai-atlas-api-openapi.yml
  format: yaml
  label: Overwing Atlas API
  slug: overwing-ai-atlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-atlas-api-openapi.yml
- filename: overwing-ai-beacon-api-openapi.yml
  format: yaml
  label: Overwing Beacon API
  slug: overwing-ai-beacon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-beacon-api-openapi.yml
- filename: overwing-ai-billing-api-openapi.yml
  format: yaml
  label: Overwing Billing API
  slug: overwing-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-billing-api-openapi.yml
- filename: overwing-ai-cad-api-openapi.yml
  format: yaml
  label: Overwing CAD API
  slug: overwing-ai-cad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-cad-api-openapi.yml
- filename: overwing-ai-evaluate-api-openapi.yml
  format: yaml
  label: Overwing Evaluate API
  slug: overwing-ai-evaluate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-evaluate-api-openapi.yml
- filename: overwing-ai-meta-api-openapi.yml
  format: yaml
  label: Overwing Meta API
  slug: overwing-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-meta-api-openapi.yml
- filename: overwing-ai-onboarding-api-openapi.yml
  format: yaml
  label: Overwing Onboarding API
  slug: overwing-ai-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-onboarding-api-openapi.yml
- filename: overwing-ai-preflight-api-openapi.yml
  format: yaml
  label: Overwing Preflight API
  slug: overwing-ai-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-preflight-api-openapi.yml
- filename: overwing-ai-rule-sets-api-openapi.yml
  format: yaml
  label: Overwing Rule sets API
  slug: overwing-ai-rule-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-rule-sets-api-openapi.yml
- filename: overwing-ai-tower-api-openapi.yml
  format: yaml
  label: Overwing Tower API
  slug: overwing-ai-tower-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overwing-ai/openapi/overwing-ai-tower-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: overwing.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 00:25:08 2027 GMT
  host: overwing.ai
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
name: Overwing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Overwing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Overwing
provider_slug: overwing-ai
slug: overwing-ai-domain-security
source_filename: overwing-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: overwing.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:25:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: overwing.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/overwing-ai/security/overwing-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Guardrails
- Legacy Systems
- IBM
- SAP
---
