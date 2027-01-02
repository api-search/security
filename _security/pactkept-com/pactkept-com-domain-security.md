---
api_specs:
- filename: pactkept-com-changes-api-openapi.yml
  format: yaml
  label: PactKept Changes API
  slug: pactkept-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-changes-api-openapi.yml
- filename: pactkept-com-check-api-openapi.yml
  format: yaml
  label: PactKept Check API
  slug: pactkept-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-check-api-openapi.yml
- filename: pactkept-com-deal-api-openapi.yml
  format: yaml
  label: PactKept Deal API
  slug: pactkept-com-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-deal-api-openapi.yml
- filename: pactkept-com-directory-api-openapi.yml
  format: yaml
  label: PactKept Directory API
  slug: pactkept-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-directory-api-openapi.yml
- filename: pactkept-com-log-api-openapi.yml
  format: yaml
  label: PactKept Log API
  slug: pactkept-com-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-log-api-openapi.yml
- filename: pactkept-com-mcp-api-openapi.yml
  format: yaml
  label: PactKept MCP API
  slug: pactkept-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-mcp-api-openapi.yml
- filename: pactkept-com-proof-api-openapi.yml
  format: yaml
  label: PactKept Proof API
  slug: pactkept-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-proof-api-openapi.yml
- filename: pactkept-com-receipt-api-openapi.yml
  format: yaml
  label: PactKept Receipt API
  slug: pactkept-com-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-receipt-api-openapi.yml
- filename: pactkept-com-record-api-openapi.yml
  format: yaml
  label: PactKept Record API
  slug: pactkept-com-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-record-api-openapi.yml
- filename: pactkept-com-registries-api-openapi.yml
  format: yaml
  label: PactKept Registries API
  slug: pactkept-com-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-registries-api-openapi.yml
- filename: pactkept-com-status-api-openapi.yml
  format: yaml
  label: PactKept Status API
  slug: pactkept-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-status-api-openapi.yml
- filename: pactkept-com-well-known-api-openapi.yml
  format: yaml
  label: PactKept .well Known API
  slug: pactkept-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pactkept.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 17 19:21:19 2027 GMT
  host: pactkept.com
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
name: PactKept Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PactKept, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PactKept
provider_slug: pactkept-com
slug: pactkept-com-domain-security
source_filename: pactkept-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pactkept.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:21:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pactkept.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pactkept-com/security/pactkept-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Agentic Commerce
- Arbitration
- Reputation
- Trust
- Business Verification
- MCP
---
