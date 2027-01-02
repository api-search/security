---
api_specs:
- filename: m2msentinel-com-capabilities-api-openapi.yml
  format: yaml
  label: M2M Sentinel Capabilities API
  slug: m2msentinel-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-capabilities-api-openapi.yml
- filename: m2msentinel-com-demo-api-openapi.yml
  format: yaml
  label: M2M Sentinel Demo API
  slug: m2msentinel-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-demo-api-openapi.yml
- filename: m2msentinel-com-keys-api-openapi.yml
  format: yaml
  label: M2M Sentinel Keys API
  slug: m2msentinel-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-keys-api-openapi.yml
- filename: m2msentinel-com-market-api-openapi.yml
  format: yaml
  label: M2M Sentinel Market API
  slug: m2msentinel-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-market-api-openapi.yml
- filename: m2msentinel-com-mcp-api-openapi.yml
  format: yaml
  label: M2M Sentinel MCP API
  slug: m2msentinel-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-mcp-api-openapi.yml
- filename: m2msentinel-com-onboarding-api-openapi.yml
  format: yaml
  label: M2M Sentinel Onboarding API
  slug: m2msentinel-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-onboarding-api-openapi.yml
- filename: m2msentinel-com-operator-api-openapi.yml
  format: yaml
  label: M2M Sentinel Operator API
  slug: m2msentinel-com-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-operator-api-openapi.yml
- filename: m2msentinel-com-status-api-openapi.yml
  format: yaml
  label: M2M Sentinel Status API
  slug: m2msentinel-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m2msentinel-com/openapi/m2msentinel-com-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: m2msentinel.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 22:17:18 2027 GMT
  host: www.m2msentinel.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 16 09:04:17 2027 GMT
  host: api.m2msentinel.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 22:17:18 2027 GMT
  host: m2msentinel.com
  hsts: true
  hsts_max_age: 63072000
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
name: M2M Sentinel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for M2M Sentinel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: M2M Sentinel
provider_slug: m2msentinel-com
slug: m2msentinel-com-domain-security
source_filename: m2msentinel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.m2msentinel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:17:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.m2msentinel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 09:04:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: m2msentinel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:17:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: m2msentinel.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/m2msentinel-com/security/m2msentinel-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Integration
- JavaScript
- TypeScript
- Blockchain
---
