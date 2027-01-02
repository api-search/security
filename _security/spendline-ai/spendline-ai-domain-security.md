---
api_specs:
- filename: spendline-ai-budgets-api-openapi.yml
  format: yaml
  label: Spendline Budgets API
  slug: spendline-ai-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-budgets-api-openapi.yml
- filename: spendline-ai-connect-api-openapi.yml
  format: yaml
  label: Spendline Connect API
  slug: spendline-ai-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-connect-api-openapi.yml
- filename: spendline-ai-discovery-api-openapi.yml
  format: yaml
  label: Spendline Discovery API
  slug: spendline-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-discovery-api-openapi.yml
- filename: spendline-ai-onboarding-api-openapi.yml
  format: yaml
  label: Spendline Onboarding API
  slug: spendline-ai-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-onboarding-api-openapi.yml
- filename: spendline-ai-policies-api-openapi.yml
  format: yaml
  label: Spendline Policies API
  slug: spendline-ai-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-policies-api-openapi.yml
- filename: spendline-ai-proxy-api-openapi.yml
  format: yaml
  label: Spendline Proxy API
  slug: spendline-ai-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-proxy-api-openapi.yml
- filename: spendline-ai-rerouting-api-openapi.yml
  format: yaml
  label: Spendline Rerouting API
  slug: spendline-ai-rerouting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-rerouting-api-openapi.yml
- filename: spendline-ai-verification-api-openapi.yml
  format: yaml
  label: Spendline Verification API
  slug: spendline-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendline-ai/openapi/spendline-ai-verification-api-openapi.yml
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
  domain: spendline.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 14 23:59:59 2027 GMT
  host: www.spendline.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spendline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spendline, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spendline
provider_slug: spendline-ai
slug: spendline-ai-domain-security
source_filename: spendline-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spendline.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spendline.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spendline-ai/security/spendline-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- FinOps
- B2B
- Cost Management
- Software-as-a-Service
---
