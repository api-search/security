---
api_specs:
- filename: craigmbrown-com-a2a-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) A2a API
  slug: craigmbrown-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-a2a-api-openapi.yml
- filename: craigmbrown-com-bundle-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Bundle API
  slug: craigmbrown-com-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-bundle-api-openapi.yml
- filename: craigmbrown-com-discovery-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Discovery API
  slug: craigmbrown-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-discovery-api-openapi.yml
- filename: craigmbrown-com-execution-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Execution API
  slug: craigmbrown-com-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-execution-api-openapi.yml
- filename: craigmbrown-com-identity-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Identity API
  slug: craigmbrown-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-identity-api-openapi.yml
- filename: craigmbrown-com-payment-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Payment API
  slug: craigmbrown-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-payment-api-openapi.yml
- filename: craigmbrown-com-provider-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Provider API
  slug: craigmbrown-com-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-provider-api-openapi.yml
- filename: craigmbrown-com-utility-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Utility API
  slug: craigmbrown-com-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-utility-api-openapi.yml
- filename: craigmbrown-com-verify-us-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Verify Us API
  slug: craigmbrown-com-verify-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-verify-us-api-openapi.yml
- filename: craigmbrown-com-webhooks-asyncapi.json
  format: json
  label: Craig Brown (BlindOracle) Job Webhooks
  slug: craigmbrown-com-job-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/craigmbrown-com/asyncapi/craigmbrown-com-webhooks-asyncapi.json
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
  domain: craigmbrown.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 11:16:30 2027 GMT
  host: craigmbrown.com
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
- cert_expires: Feb 26 11:16:30 2027 GMT
  host: api.craigmbrown.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Craig Brown (BlindOracle) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Craig Brown (BlindOracle), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Craig Brown (BlindOracle)
provider_slug: craigmbrown-com
slug: craigmbrown-com-domain-security
source_filename: craigmbrown-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: craigmbrown.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:16:30 2027 GMT\n  hsts: false\n- host: api.craigmbrown.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:16:30 2027 GMT\n  hsts: false\ndomains:\n- domain: craigmbrown.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/craigmbrown-com/security/craigmbrown-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Agents
- Agent Marketplace
- Security Audits
- x402
- Payments
- Blockchain
- MCP
- A2A
- Trust
---
