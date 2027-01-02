---
api_specs:
- filename: untax-io-audits-api-openapi.yml
  format: yaml
  label: Untax Audits API
  slug: untax-io-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-audits-api-openapi.yml
- filename: untax-io-escrow-api-openapi.yml
  format: yaml
  label: Untax Escrow API
  slug: untax-io-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-escrow-api-openapi.yml
- filename: untax-io-evidence-api-openapi.yml
  format: yaml
  label: Untax Evidence API
  slug: untax-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-evidence-api-openapi.yml
- filename: untax-io-mcp-api-openapi.yml
  format: yaml
  label: Untax MCP API
  slug: untax-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-mcp-api-openapi.yml
- filename: untax-io-microtransactions-api-openapi.yml
  format: yaml
  label: Untax Microtransactions API
  slug: untax-io-microtransactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-microtransactions-api-openapi.yml
- filename: untax-io-oauth-api-openapi.yml
  format: yaml
  label: Untax OAuth API
  slug: untax-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-oauth-api-openapi.yml
- filename: untax-io-pay-api-openapi.yml
  format: yaml
  label: Untax Pay API
  slug: untax-io-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-pay-api-openapi.yml
- filename: untax-io-properties-api-openapi.yml
  format: yaml
  label: Untax Properties API
  slug: untax-io-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-properties-api-openapi.yml
- filename: untax-io-veteran-api-openapi.yml
  format: yaml
  label: Untax Veteran API
  slug: untax-io-veteran-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-veteran-api-openapi.yml
- filename: untax-io-webhooks-api-openapi.yml
  format: yaml
  label: Untax Webhooks API
  slug: untax-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: untax.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 20:30:23 2027 GMT
  host: untax.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Untax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Untax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Untax
provider_slug: untax-io
slug: untax-io-domain-security
source_filename: untax-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: untax.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:30:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: untax.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/untax-io/security/untax-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Property Tax
- Veteran Owned
- Real Estate
- Financial Tech
---
