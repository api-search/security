---
api_specs:
- filename: myfooddata-com-foods-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Foods API
  slug: myfooddata-com-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-foods-api-openapi.yml
- filename: myfooddata-com-health-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Health API
  slug: myfooddata-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-health-api-openapi.yml
- filename: myfooddata-com-mcp-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API MCP API
  slug: myfooddata-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-mcp-api-openapi.yml
- filename: myfooddata-com-plans-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Plans API
  slug: myfooddata-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-plans-api-openapi.yml
- filename: myfooddata-com-recipes-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Recipes API
  slug: myfooddata-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-recipes-api-openapi.yml
- filename: myfooddata-com-search-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Search API
  slug: myfooddata-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: myfooddata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 15 23:59:59 2027 GMT
  host: www.myfooddata.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MyFoodData Nutrition API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyFoodData Nutrition API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MyFoodData Nutrition API
provider_slug: myfooddata-com
slug: myfooddata-com-domain-security
source_filename: myfooddata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.myfooddata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: myfooddata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myfooddata-com/security/myfooddata-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Nutrition
- Food Data
- Free
- Database
---
