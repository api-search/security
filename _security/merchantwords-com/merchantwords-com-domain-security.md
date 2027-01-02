---
api_specs:
- filename: merchantwords-com-account-api-openapi.yml
  format: yaml
  label: MerchantWords Account API
  slug: merchantwords-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantwords-com/openapi/merchantwords-com-account-api-openapi.yml
- filename: merchantwords-com-asin-api-openapi.yml
  format: yaml
  label: MerchantWords Asin API
  slug: merchantwords-com-asin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantwords-com/openapi/merchantwords-com-asin-api-openapi.yml
- filename: merchantwords-com-bulk-asins-api-openapi.yml
  format: yaml
  label: MerchantWords Bulk Asins API
  slug: merchantwords-com-bulk-asins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantwords-com/openapi/merchantwords-com-bulk-asins-api-openapi.yml
- filename: merchantwords-com-bulk-keywords-api-openapi.yml
  format: yaml
  label: MerchantWords Bulk Keywords API
  slug: merchantwords-com-bulk-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantwords-com/openapi/merchantwords-com-bulk-keywords-api-openapi.yml
- filename: merchantwords-com-keyword-api-openapi.yml
  format: yaml
  label: MerchantWords Keyword API
  slug: merchantwords-com-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantwords-com/openapi/merchantwords-com-keyword-api-openapi.yml
- filename: merchantwords-com-keyword-search-api-openapi.yml
  format: yaml
  label: MerchantWords Keyword Search API
  slug: merchantwords-com-keyword-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantwords-com/openapi/merchantwords-com-keyword-search-api-openapi.yml
- filename: merchantwords-com-markets-api-openapi.yml
  format: yaml
  label: MerchantWords Markets API
  slug: merchantwords-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantwords-com/openapi/merchantwords-com-markets-api-openapi.yml
- filename: merchantwords-com-ranked-keywords-api-openapi.yml
  format: yaml
  label: MerchantWords Ranked Keywords API
  slug: merchantwords-com-ranked-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantwords-com/openapi/merchantwords-com-ranked-keywords-api-openapi.yml
- filename: merchantwords-com-related-keywords-api-openapi.yml
  format: yaml
  label: MerchantWords Related Keywords API
  slug: merchantwords-com-related-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantwords-com/openapi/merchantwords-com-related-keywords-api-openapi.yml
- filename: merchantwords-com-serp-api-openapi.yml
  format: yaml
  label: MerchantWords Serp API
  slug: merchantwords-com-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantwords-com/openapi/merchantwords-com-serp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: merchantwords.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 12 20:16:14 2027 GMT
  host: www.merchantwords.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 09:38:43 2027 GMT
  host: api.merchantwords.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MerchantWords Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MerchantWords, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MerchantWords
provider_slug: merchantwords-com
slug: merchantwords-com-domain-security
source_filename: merchantwords-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.merchantwords.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:16:14 2027 GMT\n  hsts: null\n- host: api.merchantwords.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:38:43 2027 GMT\n  hsts: false\ndomains:\n- domain: merchantwords.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/merchantwords-com/security/merchantwords-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Amazon
- Keyword Research
- Data Analytics
- Software-as-a-Service
---
