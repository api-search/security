---
api_specs:
- filename: specproof-ai-admin-api-openapi.yml
  format: yaml
  label: SpecProof Admin API
  slug: specproof-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-admin-api-openapi.yml
- filename: specproof-ai-api-keys-api-openapi.yml
  format: yaml
  label: SpecProof Api Keys API
  slug: specproof-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-api-keys-api-openapi.yml
- filename: specproof-ai-auth-api-openapi.yml
  format: yaml
  label: SpecProof Auth API
  slug: specproof-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-auth-api-openapi.yml
- filename: specproof-ai-billing-api-openapi.yml
  format: yaml
  label: SpecProof Billing API
  slug: specproof-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-billing-api-openapi.yml
- filename: specproof-ai-charting-api-openapi.yml
  format: yaml
  label: SpecProof Charting API
  slug: specproof-ai-charting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-charting-api-openapi.yml
- filename: specproof-ai-generation-api-openapi.yml
  format: yaml
  label: SpecProof Generation API
  slug: specproof-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-generation-api-openapi.yml
- filename: specproof-ai-health-api-openapi.yml
  format: yaml
  label: SpecProof Health API
  slug: specproof-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-health-api-openapi.yml
- filename: specproof-ai-impact-api-openapi.yml
  format: yaml
  label: SpecProof Impact API
  slug: specproof-ai-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-impact-api-openapi.yml
- filename: specproof-ai-internal-api-openapi.yml
  format: yaml
  label: SpecProof Internal API
  slug: specproof-ai-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-internal-api-openapi.yml
- filename: specproof-ai-mcp-api-openapi.yml
  format: yaml
  label: SpecProof MCP API
  slug: specproof-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-mcp-api-openapi.yml
- filename: specproof-ai-orgs-api-openapi.yml
  format: yaml
  label: SpecProof Orgs API
  slug: specproof-ai-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-orgs-api-openapi.yml
- filename: specproof-ai-requirements-api-openapi.yml
  format: yaml
  label: SpecProof Requirements API
  slug: specproof-ai-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-requirements-api-openapi.yml
- filename: specproof-ai-support-api-openapi.yml
  format: yaml
  label: SpecProof Support API
  slug: specproof-ai-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-support-api-openapi.yml
- filename: specproof-ai-team-api-openapi.yml
  format: yaml
  label: SpecProof Team API
  slug: specproof-ai-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-team-api-openapi.yml
- filename: specproof-ai-usage-api-openapi.yml
  format: yaml
  label: SpecProof Usage API
  slug: specproof-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/specproof-ai/openapi/specproof-ai-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: specproof.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: specproof.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: portal.specproof.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: api.specproof.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SpecProof Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpecProof, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: SpecProof
provider_slug: specproof-ai
slug: specproof-ai-domain-security
source_filename: specproof-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: specproof.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: false\n- host: portal.specproof.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: false\n- host: api.specproof.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: specproof.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/specproof-ai/security/specproof-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Patents
- Standards
- Claim Chart
- Verification
---
