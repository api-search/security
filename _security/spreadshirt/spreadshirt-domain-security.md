---
api_specs:
- filename: spreadshirt-articles-api-openapi.yml
  format: yaml
  label: Spreadshirt Articles API
  slug: spreadshirt-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spreadshirt/openapi/spreadshirt-articles-api-openapi.yml
- filename: spreadshirt-authentication-api-openapi.yml
  format: yaml
  label: Spreadshirt Authentication API
  slug: spreadshirt-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spreadshirt/openapi/spreadshirt-authentication-api-openapi.yml
- filename: spreadshirt-designs-api-openapi.yml
  format: yaml
  label: Spreadshirt Designs API
  slug: spreadshirt-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spreadshirt/openapi/spreadshirt-designs-api-openapi.yml
- filename: spreadshirt-orders-api-openapi.yml
  format: yaml
  label: Spreadshirt Orders API
  slug: spreadshirt-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spreadshirt/openapi/spreadshirt-orders-api-openapi.yml
- filename: spreadshirt-product-types-api-openapi.yml
  format: yaml
  label: Spreadshirt Product Types API
  slug: spreadshirt-product-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spreadshirt/openapi/spreadshirt-product-types-api-openapi.yml
- filename: spreadshirt-stocks-api-openapi.yml
  format: yaml
  label: Spreadshirt Stocks API
  slug: spreadshirt-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spreadshirt/openapi/spreadshirt-stocks-api-openapi.yml
- filename: spreadshirt-subscriptions-api-openapi.yml
  format: yaml
  label: Spreadshirt Subscriptions API
  slug: spreadshirt-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spreadshirt/openapi/spreadshirt-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spreadshirt.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spreadshirt.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 12 14:38:15 2027 GMT
  host: www.spreadshirt.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 12:48:45 2027 GMT
  host: developer.spreadshirt.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 12:48:45 2027 GMT
  host: api.spreadshirt.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spreadshirt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spreadshirt, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Spreadshirt
provider_slug: spreadshirt
slug: spreadshirt-domain-security
source_filename: spreadshirt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spreadshirt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:38:15 2027 GMT\n  hsts: null\n- host: developer.spreadshirt.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:48:45 2027 GMT\n  hsts: false\n- host: api.spreadshirt.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:48:45 2027 GMT\n  hsts: null\ndomains:\n- domain: spreadshirt.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: spreadshirt.net\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spreadshirt/security/spreadshirt-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Consumer
- Print on Demand
- E-Commerce
- Apparel
- Custom Merchandise
- Fulfillment
- Dropshipping
- Webhook
---
