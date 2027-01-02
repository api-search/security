---
api_specs:
- filename: horsetruth-horses-api-openapi.yml
  format: yaml
  label: Horse Truth Horses API
  slug: horsetruth-horses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horsetruth/openapi/horsetruth-horses-api-openapi.yml
- filename: horsetruth-identity-api-openapi.yml
  format: yaml
  label: Horse Truth Identity API
  slug: horsetruth-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horsetruth/openapi/horsetruth-identity-api-openapi.yml
- filename: horsetruth-machine-api-openapi.yml
  format: yaml
  label: Horse Truth Machine API
  slug: horsetruth-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horsetruth/openapi/horsetruth-machine-api-openapi.yml
- filename: horsetruth-mcp-api-openapi.yml
  format: yaml
  label: Horse Truth MCP API
  slug: horsetruth-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horsetruth/openapi/horsetruth-mcp-api-openapi.yml
- filename: horsetruth-sandbox-api-openapi.yml
  format: yaml
  label: Horse Truth Sandbox API
  slug: horsetruth-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horsetruth/openapi/horsetruth-sandbox-api-openapi.yml
- filename: horsetruth-x402-api-openapi.yml
  format: yaml
  label: Horse Truth X402 API
  slug: horsetruth-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horsetruth/openapi/horsetruth-x402-api-openapi.yml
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
  domain: horsetruth.com.au
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: horsestruth.com.au
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: horsetruth.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''horsetruth.'
- host: horsestruth.com.au
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Horse Truth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Horse Truth, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Horse Truth
provider_slug: horsetruth
slug: horsetruth-domain-security
source_filename: horsetruth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: horsetruth.com.au\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''horsetruth.'\n  hsts: null\n- host: horsestruth.com.au\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: horsetruth.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: horsestruth.com.au\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/horsetruth/security/horsetruth-domain-security.yml
summary_line: DMARC
tags:
- Racehorse Intelligence
- Horse Reports
- Developers
- Trainers
---
