---
api_specs:
- filename: airspace-technologies-address-books-api-openapi.yml
  format: yaml
  label: Airspace Technologies Address Books API
  slug: airspace-technologies-address-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airspace-technologies/openapi/airspace-technologies-address-books-api-openapi.yml
- filename: airspace-technologies-invoices-api-openapi.yml
  format: yaml
  label: Airspace Technologies Invoices API
  slug: airspace-technologies-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airspace-technologies/openapi/airspace-technologies-invoices-api-openapi.yml
- filename: airspace-technologies-labels-api-openapi.yml
  format: yaml
  label: Airspace Technologies Labels API
  slug: airspace-technologies-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airspace-technologies/openapi/airspace-technologies-labels-api-openapi.yml
- filename: airspace-technologies-orders-api-openapi.yml
  format: yaml
  label: Airspace Technologies Orders API
  slug: airspace-technologies-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airspace-technologies/openapi/airspace-technologies-orders-api-openapi.yml
- filename: airspace-technologies-piece-libraries-api-openapi.yml
  format: yaml
  label: Airspace Technologies Piece Libraries API
  slug: airspace-technologies-piece-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airspace-technologies/openapi/airspace-technologies-piece-libraries-api-openapi.yml
- filename: airspace-technologies-quotes-api-openapi.yml
  format: yaml
  label: Airspace Technologies Quotes API
  slug: airspace-technologies-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airspace-technologies/openapi/airspace-technologies-quotes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "amazontrust.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: airspace.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - notion
  - slack
hosts:
- cert_expires: Jan 29 21:25:33 2027 GMT
  host: www.airspace.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 05:39:13 2027 GMT
  host: api.airspace.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Airspace Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airspace Technologies, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Airspace Technologies
provider_slug: airspace-technologies
slug: airspace-technologies-domain-security
source_filename: airspace-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airspace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:25:33 2027 GMT\n  hsts: false\n- host: api.airspace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:39:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: airspace.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - notion\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airspace-technologies/security/airspace-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Shipping
- Freight
- Supply Chain
- Transportation
- Webhook
- Order
---
