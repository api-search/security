---
api_specs:
- filename: fermat-pixel-asyncapi.yml
  format: yaml
  label: FERMAT Pixel v2
  slug: fermat-pixel-v2
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/fermat/asyncapi/fermat-pixel-asyncapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fermatcommerce.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 13 22:12:02 2027 GMT
  host: www.fermatcommerce.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 01:18:38 2027 GMT
  host: help.fermatcommerce.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 11:12:20 2027 GMT
  host: mcp.fermatcommerce.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fermat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fermat, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Fermat
provider_slug: fermat
slug: fermat-domain-security
source_filename: fermat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fermatcommerce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:12:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.fermatcommerce.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 01:18:38 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: mcp.fermatcommerce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:12:20 2027 GMT\n  hsts: null\ndomains:\n- domain: fermatcommerce.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fermat/security/fermat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Commerce
- E-Commerce
- Personalization
- Analytics
- Conversion Rate Optimization
- Artificial Intelligence
- Merchandising
- MCP
- Agentic Commerce
- Session Replay
- Experimentation
- Attribution
---
