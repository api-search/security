---
api_specs:
- filename: united-natural-foods-insights-api-openapi.yml
  format: yaml
  label: United Natural Foods (UNFI) Insights API
  slug: united-natural-foods-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-natural-foods/openapi/united-natural-foods-insights-api-openapi.yml
- filename: united-natural-foods-orders-api-openapi.yml
  format: yaml
  label: United Natural Foods (UNFI) Orders API
  slug: united-natural-foods-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-natural-foods/openapi/united-natural-foods-orders-api-openapi.yml
- filename: united-natural-foods-products-api-openapi.yml
  format: yaml
  label: United Natural Foods (UNFI) Products API
  slug: united-natural-foods-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-natural-foods/openapi/united-natural-foods-products-api-openapi.yml
- filename: united-natural-foods-suppliers-api-openapi.yml
  format: yaml
  label: United Natural Foods (UNFI) Suppliers API
  slug: united-natural-foods-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-natural-foods/openapi/united-natural-foods-suppliers-api-openapi.yml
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
  domain: unfi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
hosts:
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: www.unfi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: suppliers.unfi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: api.unfi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: United Natural Foods (UNFI) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for United Natural Foods (UNFI), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: United Natural Foods (UNFI)
provider_slug: united-natural-foods
slug: united-natural-foods-domain-security
source_filename: united-natural-foods-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: suppliers.unfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.unfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: unfi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/united-natural-foods/security/united-natural-foods-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Food Distribution
- Wholesale
- Natural Foods
- Supply Chain
- Fortune 500
---
