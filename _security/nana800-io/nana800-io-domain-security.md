---
api_specs:
- filename: nana800-io-node-api-openapi.yml
  format: yaml
  label: nana800 Node API
  slug: nana800-io-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-node-api-openapi.yml
- filename: nana800-io-node-process-api-openapi.yml
  format: yaml
  label: nana800 Node Process API
  slug: nana800-io-node-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-node-process-api-openapi.yml
- filename: nana800-io-payment-account-api-openapi.yml
  format: yaml
  label: nana800 Payment Account API
  slug: nana800-io-payment-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-payment-account-api-openapi.yml
- filename: nana800-io-project-api-openapi.yml
  format: yaml
  label: nana800 Project API
  slug: nana800-io-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-project-api-openapi.yml
- filename: nana800-io-scheme-api-openapi.yml
  format: yaml
  label: nana800 Scheme API
  slug: nana800-io-scheme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-scheme-api-openapi.yml
- filename: nana800-io-scheme-process-api-openapi.yml
  format: yaml
  label: nana800 Scheme Process API
  slug: nana800-io-scheme-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-scheme-process-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: nana800.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 14:29:42 2027 GMT
  host: nana800.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: nana800 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for nana800, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: nana800
provider_slug: nana800-io
slug: nana800-io-domain-security
source_filename: nana800-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nana800.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:29:42 2027 GMT\n  hsts: false\ndomains:\n- domain: nana800.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nana800-io/security/nana800-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Automation
- No-Code
- Workflows
- Integration
- Analytics
- MCP
- Russia
---
