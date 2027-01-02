---
api_specs:
- filename: civic-pass-api-openapi.yml
  format: yaml
  label: Civic Pass API
  slug: civic-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civic/openapi/civic-pass-api-openapi.yml
- filename: civic-piirequest-api-openapi.yml
  format: yaml
  label: Civic Piirequest API
  slug: civic-piirequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civic/openapi/civic-piirequest-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: civic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 01:13:28 2027 GMT
  host: www.civic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.civic.com
  https: false
  https_record:
    present: false
- host: docs.civic.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Civic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Civic, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Civic
provider_slug: civic
slug: civic-domain-security
source_filename: civic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.civic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 01:13:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.civic.com\n  https_record:\n    present: false\n  https: false\n- host: docs.civic.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: civic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/civic/security/civic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Authentication
- Digital Identity
- Identity Verification
- KYC
- MCP
- OAuth
- Security
- Solana
- Web3
- Wallets
---
