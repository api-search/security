---
api_specs:
- filename: costsegsmart-com-openapi-generated.yml
  format: yaml
  label: Cost Seg Smart API
  slug: costsegsmart-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costsegsmart-com/openapi/_ae-authored/costsegsmart-com-openapi-generated.yml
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
  domain: costsegsmart.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Jan 19 06:42:57 2027 GMT
  host: costsegsmart.com
  hsts: true
  hsts_max_age: 31536000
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
name: Cost Seg Smart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cost Seg Smart, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cost Seg Smart
provider_slug: costsegsmart-com
slug: costsegsmart-com-domain-security
source_filename: costsegsmart-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: costsegsmart.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:42:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: costsegsmart.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/costsegsmart-com/security/costsegsmart-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cost Segregation
- Tax
- Depreciation
- Real Estate
- Accounting
- MCP
- Agentic Commerce
---
