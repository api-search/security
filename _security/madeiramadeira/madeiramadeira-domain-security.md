---
api_specs:
- filename: madeiramadeira-callbacks-api-openapi.yml
  format: yaml
  label: Madeiramadeira Callbacks API
  slug: madeiramadeira-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madeiramadeira/openapi/madeiramadeira-callbacks-api-openapi.yml
- filename: madeiramadeira-categorias-api-openapi.yml
  format: yaml
  label: Madeiramadeira Categorias API
  slug: madeiramadeira-categorias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madeiramadeira/openapi/madeiramadeira-categorias-api-openapi.yml
- filename: madeiramadeira-financeiro-api-openapi.yml
  format: yaml
  label: Madeiramadeira Financeiro API
  slug: madeiramadeira-financeiro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madeiramadeira/openapi/madeiramadeira-financeiro-api-openapi.yml
- filename: madeiramadeira-frete-api-openapi.yml
  format: yaml
  label: Madeiramadeira Frete API
  slug: madeiramadeira-frete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madeiramadeira/openapi/madeiramadeira-frete-api-openapi.yml
- filename: madeiramadeira-mensageria-api-openapi.yml
  format: yaml
  label: Madeiramadeira Mensageria API
  slug: madeiramadeira-mensageria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madeiramadeira/openapi/madeiramadeira-mensageria-api-openapi.yml
- filename: madeiramadeira-pedido-api-openapi.yml
  format: yaml
  label: Madeiramadeira Pedido API
  slug: madeiramadeira-pedido-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madeiramadeira/openapi/madeiramadeira-pedido-api-openapi.yml
- filename: madeiramadeira-produtos-api-openapi.yml
  format: yaml
  label: Madeiramadeira Produtos API
  slug: madeiramadeira-produtos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madeiramadeira/openapi/madeiramadeira-produtos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: madeiramadeira.com.br
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getpostman.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 13 20:09:36 2027 GMT
  host: www.madeiramadeira.com.br
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 03:55:46 2027 GMT
  host: documenter.getpostman.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  7 00:16:53 2027 GMT
  host: marketplace.madeiramadeira.com.br
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Madeiramadeira Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Madeiramadeira, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Madeiramadeira
provider_slug: madeiramadeira
slug: madeiramadeira-domain-security
source_filename: madeiramadeira-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.madeiramadeira.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:09:36 2027 GMT\n  hsts: false\n- host: documenter.getpostman.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 03:55:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: marketplace.madeiramadeira.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  7 00:16:53 2027 GMT\n  hsts: false\ndomains:\n- domain: madeiramadeira.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n\
  \  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getpostman.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/madeiramadeira/security/madeiramadeira-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Marketplace
- Retail
- Home Goods
- Furniture
- Brazil
- Seller Integration
- Product Catalog
- Order
- Shipping
- Logistics
---
