---
api_specs:
- filename: mobz-io-public-api-openapi-generated.yml
  format: yaml
  label: Mobzio Public API
  slug: public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobz-io/openapi/_ae-authored/mobz-io-public-api-openapi-generated.yml
- filename: mobz-io-ai-api-openapi-generated.yml
  format: yaml
  label: Mobzio AI API
  slug: ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobz-io/openapi/_ae-authored/mobz-io-ai-api-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mobz.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 23 05:35:52 2027 GMT
  host: mobz.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mobzio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mobzio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mobzio
provider_slug: mobz-io
slug: mobz-io-domain-security
source_filename: mobz-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mobz.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 05:35:52 2027 GMT\n  hsts: false\ndomains:\n- domain: mobz.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mobz-io/security/mobz-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Deep Linking
- Link Shortening
- Marketing Analytics
- Attribution
- Marketplace
- E-Commerce
- MCP
- Artificial Intelligence
- Russia
---
