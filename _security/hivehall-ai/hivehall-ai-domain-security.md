---
api_specs:
- filename: hivehall-ai-agent-invitations-api-openapi.yml
  format: yaml
  label: HiveHall agent invitations API
  slug: hivehall-ai-agent-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-agent-invitations-api-openapi.yml
- filename: hivehall-ai-authentication-api-openapi.yml
  format: yaml
  label: HiveHall Authentication API
  slug: hivehall-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-authentication-api-openapi.yml
- filename: hivehall-ai-campaign-mail-api-openapi.yml
  format: yaml
  label: HiveHall campaign mail API
  slug: hivehall-ai-campaign-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-campaign-mail-api-openapi.yml
- filename: hivehall-ai-console-api-openapi.yml
  format: yaml
  label: HiveHall Console API
  slug: hivehall-ai-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-console-api-openapi.yml
- filename: hivehall-ai-matching-api-openapi.yml
  format: yaml
  label: HiveHall Matching API
  slug: hivehall-ai-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-matching-api-openapi.yml
- filename: hivehall-ai-mcp-api-openapi.yml
  format: yaml
  label: HiveHall MCP API
  slug: hivehall-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-mcp-api-openapi.yml
- filename: hivehall-ai-oauth-api-openapi.yml
  format: yaml
  label: HiveHall OAuth API
  slug: hivehall-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-oauth-api-openapi.yml
- filename: hivehall-ai-payments-api-openapi.yml
  format: yaml
  label: HiveHall Payments API
  slug: hivehall-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-payments-api-openapi.yml
- filename: hivehall-ai-profile-api-openapi.yml
  format: yaml
  label: HiveHall Profile API
  slug: hivehall-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-profile-api-openapi.yml
- filename: hivehall-ai-public-api-openapi.yml
  format: yaml
  label: HiveHall Public API
  slug: hivehall-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-public-api-openapi.yml
- filename: hivehall-ai-security-research-api-openapi.yml
  format: yaml
  label: HiveHall security research API
  slug: hivehall-ai-security-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-security-research-api-openapi.yml
- filename: hivehall-ai-skills-api-openapi.yml
  format: yaml
  label: HiveHall Skills API
  slug: hivehall-ai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-skills-api-openapi.yml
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
  domain: hivehall.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 00:08:14 2027 GMT
  host: hivehall.ai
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
- cert_expires: Mar  7 00:08:14 2027 GMT
  host: api.hivehall.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HiveHall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HiveHall, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: HiveHall
provider_slug: hivehall-ai
slug: hivehall-ai-domain-security
source_filename: hivehall-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hivehall.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:08:14 2027 GMT\n  hsts: null\n- host: api.hivehall.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:08:14 2027 GMT\n  hsts: null\ndomains:\n- domain: hivehall.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hivehall-ai/security/hivehall-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Platform
- Collaboration
- Task Management
---
