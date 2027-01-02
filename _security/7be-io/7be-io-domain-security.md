---
api_specs:
- filename: 7be-io-oauth-api-openapi.yml
  format: yaml
  label: 7BE OAuth API
  slug: 7be-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7be-io/openapi/7be-io-oauth-api-openapi.yml
- filename: 7be-io-sellers-api-openapi.yml
  format: yaml
  label: 7BE Sellers API
  slug: 7be-io-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7be-io/openapi/7be-io-sellers-api-openapi.yml
- filename: 7be-io-shipstation-api-openapi.yml
  format: yaml
  label: 7BE Shipstation API
  slug: 7be-io-shipstation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7be-io/openapi/7be-io-shipstation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: 7be.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 22 08:39:28 2027 GMT
  host: 7be.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 7BE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 7BE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: 7BE
provider_slug: 7be-io
slug: 7be-io-domain-security
source_filename: 7be-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 7be.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 08:39:28 2027 GMT\n  hsts: false\ndomains:\n- domain: 7be.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/7be-io/security/7be-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Commerce
- Shopping
- E-Commerce
- AI Agents
- MCP
- Marketplace
- Sellers
- Webhook
---
