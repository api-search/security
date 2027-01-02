---
api_specs:
- filename: duda-accounts-api-openapi.yml
  format: yaml
  label: Duda Accounts API
  slug: duda-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duda/openapi/duda-accounts-api-openapi.yml
- filename: duda-authentication-api-openapi.yml
  format: yaml
  label: Duda Authentication API
  slug: duda-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duda/openapi/duda-authentication-api-openapi.yml
- filename: duda-blog-api-openapi.yml
  format: yaml
  label: Duda Blog API
  slug: duda-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duda/openapi/duda-blog-api-openapi.yml
- filename: duda-collections-api-openapi.yml
  format: yaml
  label: Duda Collections API
  slug: duda-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duda/openapi/duda-collections-api-openapi.yml
- filename: duda-ecommerce-orders-api-openapi.yml
  format: yaml
  label: Duda eCommerce - Orders API
  slug: duda-ecommerce-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duda/openapi/duda-ecommerce-orders-api-openapi.yml
- filename: duda-ecommerce-products-api-openapi.yml
  format: yaml
  label: Duda eCommerce - Products API
  slug: duda-ecommerce-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duda/openapi/duda-ecommerce-products-api-openapi.yml
- filename: duda-pages-api-openapi.yml
  format: yaml
  label: Duda Pages API
  slug: duda-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duda/openapi/duda-pages-api-openapi.yml
- filename: duda-sites-api-openapi.yml
  format: yaml
  label: Duda Sites API
  slug: duda-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duda/openapi/duda-sites-api-openapi.yml
- filename: duda-templates-api-openapi.yml
  format: yaml
  label: Duda Templates API
  slug: duda-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duda/openapi/duda-templates-api-openapi.yml
- filename: duda-webhooks-api-openapi.yml
  format: yaml
  label: Duda Webhooks API
  slug: duda-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duda/openapi/duda-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: duda.co
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Mar 17 03:43:01 2027 GMT
  host: www.duda.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:11:27 2027 GMT
  host: developer.duda.co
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
- cert_expires: Jun 22 08:43:27 2027 GMT
  host: api.duda.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Duda Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Duda, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Duda
provider_slug: duda
slug: duda-domain-security
source_filename: duda-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.duda.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 03:43:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.duda.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:11:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.duda.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 08:43:27 2027 GMT\n  hsts: null\ndomains:\n- domain: duda.co\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n\
  \  - notion\n  - openai\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/duda/security/duda-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Website Builder
- Agencies
- White Label
- Software-as-a-Service
- E-Commerce
- CMS
---
