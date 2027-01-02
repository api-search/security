---
api_specs:
- filename: presify-io-discovery-api-openapi.yml
  format: yaml
  label: Presify Discovery API
  slug: presify-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-discovery-api-openapi.yml
- filename: presify-io-documents-api-openapi.yml
  format: yaml
  label: Presify Documents API
  slug: presify-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-documents-api-openapi.yml
- filename: presify-io-health-api-openapi.yml
  format: yaml
  label: Presify Health API
  slug: presify-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-health-api-openapi.yml
- filename: presify-io-mcp-api-openapi.yml
  format: yaml
  label: Presify MCP API
  slug: presify-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-mcp-api-openapi.yml
- filename: presify-io-oauth-api-openapi.yml
  format: yaml
  label: Presify OAuth API
  slug: presify-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: presify.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - stripe
hosts:
- cert_expires: Jun 10 11:06:04 2027 GMT
  host: presify.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 11:06:04 2027 GMT
  host: app.presify.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Presify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Presify, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Presify
provider_slug: presify-io
slug: presify-io-domain-security
source_filename: presify-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: presify.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 11:06:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.presify.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 11:06:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: presify.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/presify-io/security/presify-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Team
- Presence
- Monitoring
- Artificial Intelligence
---
