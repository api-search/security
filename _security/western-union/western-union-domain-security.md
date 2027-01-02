---
api_specs:
- filename: western-union-balances-api-openapi.yml
  format: yaml
  label: western-union Balances API
  slug: western-union-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-union/openapi/western-union-balances-api-openapi.yml
- filename: western-union-batches-api-openapi.yml
  format: yaml
  label: western-union Batches API
  slug: western-union-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-union/openapi/western-union-batches-api-openapi.yml
- filename: western-union-customers-api-openapi.yml
  format: yaml
  label: western-union Customers API
  slug: western-union-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-union/openapi/western-union-customers-api-openapi.yml
- filename: western-union-health-api-openapi.yml
  format: yaml
  label: western-union Health API
  slug: western-union-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-union/openapi/western-union-health-api-openapi.yml
- filename: western-union-orders-api-openapi.yml
  format: yaml
  label: western-union Orders API
  slug: western-union-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-union/openapi/western-union-orders-api-openapi.yml
- filename: western-union-payments-api-openapi.yml
  format: yaml
  label: western-union Payments API
  slug: western-union-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-union/openapi/western-union-payments-api-openapi.yml
- filename: western-union-quotes-api-openapi.yml
  format: yaml
  label: western-union Quotes API
  slug: western-union-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-union/openapi/western-union-quotes-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: westernunion.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
- bimi: false
  caa:
  - 0 issuewild "rapidssl.com"
  - 0 issue "comodoca.com"
  - 0 issuewild "comodoca.com"
  - 0 issue "sectigo.com"
  - 0 issue "rapidssl.com"
  - 0 issue "d-trust.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: saltedge.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: May  1 23:59:59 2027 GMT
  host: www.westernunion.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: developer.westernunion.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: wu-priora.saltedge.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The Western Union Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Western Union Company, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Western Union Company
provider_slug: western-union
slug: western-union-domain-security
source_filename: western-union-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.westernunion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: developer.westernunion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\n- host: wu-priora.saltedge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: westernunion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: saltedge.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"rapidssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"rapidssl.com\"\n  - 0 issue \"d-trust.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/western-union/security/western-union-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Financial Services
- Payments
- Money Transfer
- Remittances
- Cross-Border Payments
- Foreign Exchange
- Open Banking
- United States
---
