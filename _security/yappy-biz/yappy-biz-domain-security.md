---
api_specs:
- filename: yappy-biz-batch-api-openapi.yml
  format: yaml
  label: yappy-biz Batch API
  slug: yappy-biz-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yappy-biz/openapi/yappy-biz-batch-api-openapi.yml
- filename: yappy-biz-commerce-api-openapi.yml
  format: yaml
  label: yappy-biz Commerce API
  slug: yappy-biz-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yappy-biz/openapi/yappy-biz-commerce-api-openapi.yml
- filename: yappy-biz-discovery-api-openapi.yml
  format: yaml
  label: yappy-biz Discovery API
  slug: yappy-biz-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yappy-biz/openapi/yappy-biz-discovery-api-openapi.yml
- filename: yappy-biz-documentation-api-openapi.yml
  format: yaml
  label: yappy-biz Documentation API
  slug: yappy-biz-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yappy-biz/openapi/yappy-biz-documentation-api-openapi.yml
- filename: yappy-biz-exports-api-openapi.yml
  format: yaml
  label: yappy-biz Exports API
  slug: yappy-biz-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yappy-biz/openapi/yappy-biz-exports-api-openapi.yml
- filename: yappy-biz-product-api-openapi.yml
  format: yaml
  label: yappy-biz Product API
  slug: yappy-biz-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yappy-biz/openapi/yappy-biz-product-api-openapi.yml
- filename: yappy-biz-releases-api-openapi.yml
  format: yaml
  label: yappy-biz Releases API
  slug: yappy-biz-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yappy-biz/openapi/yappy-biz-releases-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yappy.biz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 06:47:44 2027 GMT
  host: yappy.biz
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
name: yappy-biz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for yappy-biz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: yappy-biz
provider_slug: yappy-biz
slug: yappy-biz-domain-security
source_filename: yappy-biz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yappy.biz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 06:47:44 2027 GMT\n  hsts: false\ndomains:\n- domain: yappy.biz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yappy-biz/security/yappy-biz-domain-security.yml
summary_line: TLSv1.3
tags:
- Voice
- macOS
- Automation
- Accessibility
- Productivity
---
