---
api_specs:
- filename: zyphe-com-flows-api-openapi.yml
  format: yaml
  label: Zyphe Flows API
  slug: zyphe-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-flows-api-openapi.yml
- filename: zyphe-com-sdk-aml-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: AML API'
  slug: zyphe-com-sdk-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-aml-api-openapi.yml
- filename: zyphe-com-sdk-external-alerts-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: External alerts API'
  slug: zyphe-com-sdk-external-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-external-alerts-api-openapi.yml
- filename: zyphe-com-sdk-kyb-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: KYB API'
  slug: zyphe-com-sdk-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-kyb-api-openapi.yml
- filename: zyphe-com-sdk-organizations-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: Organizations API'
  slug: zyphe-com-sdk-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-organizations-api-openapi.yml
- filename: zyphe-com-sdk-tin-check-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: TIN Check API'
  slug: zyphe-com-sdk-tin-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-tin-check-api-openapi.yml
- filename: zyphe-com-sdk-verification-requests-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: Verification Requests API'
  slug: zyphe-com-sdk-verification-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-verification-requests-api-openapi.yml
- filename: zyphe-com-transaction-monitoring-api-openapi.yml
  format: yaml
  label: Zyphe Transaction Monitoring API
  slug: zyphe-com-transaction-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-transaction-monitoring-api-openapi.yml
- filename: zyphe-com-verification-requests-api-openapi.yml
  format: yaml
  label: Zyphe Verification Requests API
  slug: zyphe-com-verification-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-verification-requests-api-openapi.yml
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
  domain: zyphe.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 12:49:25 2027 GMT
  host: zyphe.com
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
- cert_expires: Feb 12 09:41:19 2027 GMT
  host: www.zyphe.com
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
- cert_expires: Jan 23 07:19:47 2027 GMT
  host: api.zyphe.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zyphe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zyphe, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zyphe
provider_slug: zyphe-com
slug: zyphe-com-domain-security
source_filename: zyphe-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zyphe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:49:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.zyphe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:41:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.zyphe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 07:19:47 2027 GMT\n  hsts: null\ndomains:\n- domain: zyphe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zyphe-com/security/zyphe-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Compliance
- KYC
- KYB
- AML
---
