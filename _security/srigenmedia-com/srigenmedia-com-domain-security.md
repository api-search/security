---
api_specs:
- filename: srigenmedia-com-audit-api-openapi.yml
  format: yaml
  label: SriGen Media Audit API
  slug: srigenmedia-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-audit-api-openapi.yml
- filename: srigenmedia-com-auth-api-openapi.yml
  format: yaml
  label: SriGen Media Auth API
  slug: srigenmedia-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-auth-api-openapi.yml
- filename: srigenmedia-com-badge-api-openapi.yml
  format: yaml
  label: SriGen Media Badge API
  slug: srigenmedia-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-badge-api-openapi.yml
- filename: srigenmedia-com-billing-api-openapi.yml
  format: yaml
  label: SriGen Media Billing API
  slug: srigenmedia-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-billing-api-openapi.yml
- filename: srigenmedia-com-github-api-openapi.yml
  format: yaml
  label: SriGen Media GitHub API
  slug: srigenmedia-com-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-github-api-openapi.yml
- filename: srigenmedia-com-github-app-api-openapi.yml
  format: yaml
  label: SriGen Media Github App API
  slug: srigenmedia-com-github-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-github-app-api-openapi.yml
- filename: srigenmedia-com-health-api-openapi.yml
  format: yaml
  label: SriGen Media Health API
  slug: srigenmedia-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-health-api-openapi.yml
- filename: srigenmedia-com-keys-api-openapi.yml
  format: yaml
  label: SriGen Media Keys API
  slug: srigenmedia-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-keys-api-openapi.yml
- filename: srigenmedia-com-kya-api-openapi.yml
  format: yaml
  label: SriGen Media Kya API
  slug: srigenmedia-com-kya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-kya-api-openapi.yml
- filename: srigenmedia-com-mcp-api-openapi.yml
  format: yaml
  label: SriGen Media MCP API
  slug: srigenmedia-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: srigenmedia.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 03:03:46 2027 GMT
  host: srigenmedia.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SriGen Media Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SriGen Media, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SriGen Media
provider_slug: srigenmedia-com
slug: srigenmedia-com-domain-security
source_filename: srigenmedia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: srigenmedia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 03:03:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: srigenmedia.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/srigenmedia-com/security/srigenmedia-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Governance
- Compliance Verification
- Sovereign Cloud
- FinTech
- Post‑Quantum Security
---
