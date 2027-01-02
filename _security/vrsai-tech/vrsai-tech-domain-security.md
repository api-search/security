---
api_specs:
- filename: vrsai-tech-decision-optimization-api-openapi.yml
  format: yaml
  label: vrsai Decision Optimization API
  slug: vrsai-tech-decision-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-decision-optimization-api-openapi.yml
- filename: vrsai-tech-invoice-matching-api-openapi.yml
  format: yaml
  label: vrsai Invoice Matching API
  slug: vrsai-tech-invoice-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-invoice-matching-api-openapi.yml
- filename: vrsai-tech-package-security-api-openapi.yml
  format: yaml
  label: vrsai Package Security API
  slug: vrsai-tech-package-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-package-security-api-openapi.yml
- filename: vrsai-tech-payout-preflight-api-openapi.yml
  format: yaml
  label: vrsai Payout Preflight API
  slug: vrsai-tech-payout-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-payout-preflight-api-openapi.yml
- filename: vrsai-tech-sql-api-openapi.yml
  format: yaml
  label: vrsai Sql API
  slug: vrsai-tech-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-sql-api-openapi.yml
- filename: vrsai-tech-open-api-api-openapi.yml
  format: yaml
  label: vrsai Open API
  slug: vrsai-tech-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-open-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vrsai.tech
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 22:05:20 2027 GMT
  host: vrsai.tech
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
- cert_expires: Mar  8 22:05:20 2027 GMT
  host: api.vrsai.tech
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: vrsai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vrsai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: vrsai
provider_slug: vrsai-tech
slug: vrsai-tech-domain-security
source_filename: vrsai-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vrsai.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 22:05:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vrsai.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 22:05:20 2027 GMT\n  hsts: false\ndomains:\n- domain: vrsai.tech\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vrsai-tech/security/vrsai-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Machine Commerce
- Infrastructure
- Autonomous Systems
- Payments
---
