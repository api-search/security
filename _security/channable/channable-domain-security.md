---
api_specs:
- filename: channable-order-attachments-api-openapi.yml
  format: yaml
  label: Channable Order Attachments API
  slug: channable-order-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channable/openapi/channable-order-attachments-api-openapi.yml
- filename: channable-orders-api-openapi.yml
  format: yaml
  label: Channable Orders API
  slug: channable-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channable/openapi/channable-orders-api-openapi.yml
- filename: channable-returns-api-openapi.yml
  format: yaml
  label: Channable Returns API
  slug: channable-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channable/openapi/channable-returns-api-openapi.yml
- filename: channable-statistics-api-openapi.yml
  format: yaml
  label: Channable Statistics API
  slug: channable-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channable/openapi/channable-statistics-api-openapi.yml
- filename: channable-stock-updates-api-openapi.yml
  format: yaml
  label: Channable Stock Updates API
  slug: channable-stock-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channable/openapi/channable-stock-updates-api-openapi.yml
- filename: channable-transporters-api-openapi.yml
  format: yaml
  label: Channable Transporters API
  slug: channable-transporters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channable/openapi/channable-transporters-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: channable.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - miro
  - notion
  - slack
hosts:
- cert_expires: Feb 16 21:54:58 2027 GMT
  host: www.channable.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 07:07:48 2027 GMT
  host: docs.channable.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 18:05:10 2027 GMT
  host: api.channable.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Channable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Channable, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Channable
provider_slug: channable
slug: channable-domain-security
source_filename: channable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.channable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 21:54:58 2027 GMT\n  hsts: null\n- host: docs.channable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 07:07:48 2027 GMT\n  hsts: false\n- host: api.channable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 18:05:10 2027 GMT\n  hsts: false\ndomains:\n- domain: channable.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - miro\n\
  \  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/channable/security/channable-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Applicative Saas
- Feed Management
- Marketplace
- E-Commerce
- Product Data
- Order Management
- Advertising
- PPC
- Retail
---
