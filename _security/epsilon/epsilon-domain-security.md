---
api_specs:
- filename: epsilon-ads-api-openapi.yml
  format: yaml
  label: Epsilon Ads API
  slug: epsilon-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epsilon/openapi/epsilon-ads-api-openapi.yml
- filename: epsilon-catalog-products-api-openapi.yml
  format: yaml
  label: Epsilon Catalog Products API
  slug: epsilon-catalog-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epsilon/openapi/epsilon-catalog-products-api-openapi.yml
- filename: epsilon-catalogs-api-openapi.yml
  format: yaml
  label: Epsilon Catalogs API
  slug: epsilon-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epsilon/openapi/epsilon-catalogs-api-openapi.yml
- filename: epsilon-crosssellcategory-api-openapi.yml
  format: yaml
  label: Epsilon Cross Sell Category API
  slug: epsilon-crosssellcategory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epsilon/openapi/epsilon-crosssellcategory-api-openapi.yml
- filename: epsilon-customers-api-openapi.yml
  format: yaml
  label: Epsilon Customers API
  slug: epsilon-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epsilon/openapi/epsilon-customers-api-openapi.yml
- filename: epsilon-filtermapping-api-openapi.yml
  format: yaml
  label: Epsilon Filter Mapping API
  slug: epsilon-filtermapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epsilon/openapi/epsilon-filtermapping-api-openapi.yml
- filename: epsilon-orders-api-openapi.yml
  format: yaml
  label: Epsilon Orders API
  slug: epsilon-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epsilon/openapi/epsilon-orders-api-openapi.yml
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
  domain: epsilon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: citrusad.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jun 19 23:59:59 2027 GMT
  host: epsilon.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 15 10:54:09 2027 GMT
  host: developers.citrusad.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 15 15:46:24 2027 GMT
  host: eu-ads.rmn.dotomi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Epsilon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Epsilon, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Epsilon
provider_slug: epsilon
slug: epsilon-domain-security
source_filename: epsilon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: epsilon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 19 23:59:59 2027 GMT\n  hsts: false\n- host: developers.citrusad.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:54:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eu-ads.rmn.dotomi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 15:46:24 2027 GMT\n  hsts: null\ndomains:\n- domain: epsilon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: citrusad.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/epsilon/security/epsilon-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Marketing
- Advertising
- Retail Media
- AdTech
- Identity Resolution
- Customer Data
- Loyalty
- Retail
- Publicis Groupe
---
