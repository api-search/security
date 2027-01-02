---
api_specs:
- filename: torque-fi-accounts-api-openapi.yml
  format: yaml
  label: Torque Accounts API
  slug: torque-fi-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-accounts-api-openapi.yml
- filename: torque-fi-capabilities-api-openapi.yml
  format: yaml
  label: Torque Capabilities API
  slug: torque-fi-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-capabilities-api-openapi.yml
- filename: torque-fi-connect-api-openapi.yml
  format: yaml
  label: Torque Connect API
  slug: torque-fi-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-connect-api-openapi.yml
- filename: torque-fi-decide-api-openapi.yml
  format: yaml
  label: Torque Decide API
  slug: torque-fi-decide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-decide-api-openapi.yml
- filename: torque-fi-execute-api-openapi.yml
  format: yaml
  label: Torque Execute API
  slug: torque-fi-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-execute-api-openapi.yml
- filename: torque-fi-health-api-openapi.yml
  format: yaml
  label: Torque Health API
  slug: torque-fi-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-health-api-openapi.yml
- filename: torque-fi-intelligence-api-openapi.yml
  format: yaml
  label: Torque Intelligence API
  slug: torque-fi-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-intelligence-api-openapi.yml
- filename: torque-fi-mcp-api-openapi.yml
  format: yaml
  label: Torque MCP API
  slug: torque-fi-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-mcp-api-openapi.yml
- filename: torque-fi-read-api-openapi.yml
  format: yaml
  label: Torque Read API
  slug: torque-fi-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-read-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: torque.fi
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 17:36:24 2027 GMT
  host: torque.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 08:39:45 2027 GMT
  host: docs.torque.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 03:25:14 2027 GMT
  host: app.torque.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Torque Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Torque, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Torque
provider_slug: torque-fi
slug: torque-fi-domain-security
source_filename: torque-fi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: torque.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:36:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.torque.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 08:39:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.torque.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 03:25:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: torque.fi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/torque-fi/security/torque-fi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Digital Wallet
- Non-custodial
- Payments
---
