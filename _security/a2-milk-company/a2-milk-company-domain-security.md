---
api_specs:
- filename: a2-milk-company-article-listing-api-openapi.yml
  format: yaml
  label: The a2 Milk Company Article Listing API
  slug: a2-milk-company-article-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2-milk-company/openapi/a2-milk-company-article-listing-api-openapi.yml
- filename: a2-milk-company-health-api-openapi.yml
  format: yaml
  label: The a2 Milk Company Health API
  slug: a2-milk-company-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2-milk-company/openapi/a2-milk-company-health-api-openapi.yml
- filename: a2-milk-company-llms-full-txt-api-openapi.yml
  format: yaml
  label: The a2 Milk Company Llms Full.txt API
  slug: a2-milk-company-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2-milk-company/openapi/a2-milk-company-llms-full-txt-api-openapi.yml
- filename: a2-milk-company-llms-txt-api-openapi.yml
  format: yaml
  label: The a2 Milk Company Llms.txt API
  slug: a2-milk-company-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2-milk-company/openapi/a2-milk-company-llms-txt-api-openapi.yml
- filename: a2-milk-company-recipe-listing-api-openapi.yml
  format: yaml
  label: The a2 Milk Company Recipe Listing API
  slug: a2-milk-company-recipe-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2-milk-company/openapi/a2-milk-company-recipe-listing-api-openapi.yml
- filename: a2-milk-company-search-api-openapi.yml
  format: yaml
  label: The a2 Milk Company Search API
  slug: a2-milk-company-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2-milk-company/openapi/a2-milk-company-search-api-openapi.yml
- filename: a2-milk-company-sitemap-xml-api-openapi.yml
  format: yaml
  label: The a2 Milk Company Sitemap.xml API
  slug: a2-milk-company-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2-milk-company/openapi/a2-milk-company-sitemap-xml-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thea2milkcompany.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: thea2milkcompany.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: careers.thea2milkcompany.com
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
name: The a2 Milk Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The a2 Milk Company, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The a2 Milk Company
provider_slug: a2-milk-company
slug: a2-milk-company-domain-security
source_filename: a2-milk-company-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thea2milkcompany.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: careers.thea2milkcompany.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: thea2milkcompany.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a2-milk-company/security/a2-milk-company-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Dairy
- Food and Beverage
- Nutrition
- Infant Formula
- Consumer Goods
- ASX Listed
- New Zealand
---
