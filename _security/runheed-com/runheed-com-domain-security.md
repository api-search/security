---
api_specs:
- filename: runheed-com-ingest-api-openapi.yml
  format: yaml
  label: Runheed Ingest API
  slug: runheed-com-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runheed-com/openapi/runheed-com-ingest-api-openapi.yml
- filename: runheed-com-mcp-api-openapi.yml
  format: yaml
  label: Runheed MCP API
  slug: runheed-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runheed-com/openapi/runheed-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild ";"
  - 0 iodef "mailto:hello@greatwork.company"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: runheed.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 00:35:01 2027 GMT
  host: runheed.com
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
name: Runheed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Runheed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Runheed
provider_slug: runheed-com
slug: runheed-com-domain-security
source_filename: runheed-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runheed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 00:35:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: runheed.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:hello@greatwork.company\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runheed-com/security/runheed-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Error Tracking
- AI Integration
- SDK
- Pricing
---
