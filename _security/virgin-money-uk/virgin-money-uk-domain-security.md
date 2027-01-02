---
api_specs:
- filename: virgin-money-uk-atm-api-openapi.yml
  format: yaml
  label: Virgin Money UK ATM API
  slug: virgin-money-uk-atm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virgin-money-uk/openapi/virgin-money-uk-atm-api-openapi.yml
- filename: virgin-money-uk-bca-api-openapi.yml
  format: yaml
  label: Virgin Money UK BCA API
  slug: virgin-money-uk-bca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virgin-money-uk/openapi/virgin-money-uk-bca-api-openapi.yml
- filename: virgin-money-uk-branch-api-openapi.yml
  format: yaml
  label: Virgin Money UK Branch API
  slug: virgin-money-uk-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virgin-money-uk/openapi/virgin-money-uk-branch-api-openapi.yml
- filename: virgin-money-uk-ccc-api-openapi.yml
  format: yaml
  label: Virgin Money UK CCC API
  slug: virgin-money-uk-ccc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virgin-money-uk/openapi/virgin-money-uk-ccc-api-openapi.yml
- filename: virgin-money-uk-pca-api-openapi.yml
  format: yaml
  label: Virgin Money UK PCA API
  slug: virgin-money-uk-pca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virgin-money-uk/openapi/virgin-money-uk-pca-api-openapi.yml
- filename: virgin-money-uk-sme-api-openapi.yml
  format: yaml
  label: Virgin Money UK SME API
  slug: virgin-money-uk-sme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virgin-money-uk/openapi/virgin-money-uk-sme-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issue "entrust.net"
  - 0 issue "letsencrypt.org"
  - 0 issue "comodoca.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: virginmoney.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: uk.virginmoney.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: developer.virginmoney.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: api.prod.ob.virginmoney.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Virgin Money UK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Virgin Money UK, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Virgin Money UK
provider_slug: virgin-money-uk
slug: virgin-money-uk-domain-security
source_filename: virgin-money-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uk.virginmoney.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.virginmoney.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.prod.ob.virginmoney.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: virginmoney.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"comodoca.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"\
  globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/virgin-money-uk/security/virgin-money-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Services
- Banking
- Open Banking
- PSD2
- OBIE
- United Kingdom
- Payments
- Account Information
- Confirmation of Funds
- FAPI
---
