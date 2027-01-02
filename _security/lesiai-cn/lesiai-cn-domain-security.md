---
api_specs:
- filename: lesiai-cn-company-api-openapi.yml
  format: yaml
  label: 乐丝科技 LesiAI Company API
  slug: lesiai-cn-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lesiai-cn/openapi/lesiai-cn-company-api-openapi.yml
- filename: lesiai-cn-faq-api-openapi.yml
  format: yaml
  label: 乐丝科技 LesiAI Faq API
  slug: lesiai-cn-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lesiai-cn/openapi/lesiai-cn-faq-api-openapi.yml
- filename: lesiai-cn-health-api-openapi.yml
  format: yaml
  label: 乐丝科技 LesiAI Health API
  slug: lesiai-cn-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lesiai-cn/openapi/lesiai-cn-health-api-openapi.yml
- filename: lesiai-cn-products-api-openapi.yml
  format: yaml
  label: 乐丝科技 LesiAI Products API
  slug: lesiai-cn-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lesiai-cn/openapi/lesiai-cn-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lesiai.cn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 05:10:22 2027 GMT
  host: lesiai.cn
  hsts: false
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
name: 乐丝科技 LesiAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 乐丝科技 LesiAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 乐丝科技 LesiAI
provider_slug: lesiai-cn
slug: lesiai-cn-domain-security
source_filename: lesiai-cn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lesiai.cn\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 05:10:22 2027 GMT\n  hsts: false\ndomains:\n- domain: lesiai.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lesiai-cn/security/lesiai-cn-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI
- Digital Services
- Beijing
- Technology
---
