---
api_specs:
- filename: thunes-account-management-api-openapi.yml
  format: yaml
  label: Thunes Account Management API
  slug: thunes-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thunes/openapi/thunes-account-management-api-openapi.yml
- filename: thunes-connectivity-api-openapi.yml
  format: yaml
  label: Thunes Connectivity API
  slug: thunes-connectivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thunes/openapi/thunes-connectivity-api-openapi.yml
- filename: thunes-credit-parties-api-openapi.yml
  format: yaml
  label: Thunes Credit Parties API
  slug: thunes-credit-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thunes/openapi/thunes-credit-parties-api-openapi.yml
- filename: thunes-discovery-api-openapi.yml
  format: yaml
  label: Thunes Discovery API
  slug: thunes-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thunes/openapi/thunes-discovery-api-openapi.yml
- filename: thunes-quotations-api-openapi.yml
  format: yaml
  label: Thunes Quotations API
  slug: thunes-quotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thunes/openapi/thunes-quotations-api-openapi.yml
- filename: thunes-simulation-api-openapi.yml
  format: yaml
  label: Thunes Simulation API
  slug: thunes-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thunes/openapi/thunes-simulation-api-openapi.yml
- filename: thunes-transactions-api-openapi.yml
  format: yaml
  label: Thunes Transactions API
  slug: thunes-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thunes/openapi/thunes-transactions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:infrastructure+sslalerts@thunes.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thunes.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - slack
hosts:
- cert_expires: May 18 23:59:59 2027 GMT
  host: www.thunes.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: docs.thunes.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.thunes.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Thunes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thunes, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Thunes
provider_slug: thunes
slug: thunes-domain-security
source_filename: thunes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thunes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: null\n- host: docs.thunes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.thunes.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: thunes.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:infrastructure+sslalerts@thunes.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - slack\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thunes/security/thunes-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Cross-Border
- Payments
- Foreign Exchange
- Mobile Money
- Cross-Border Payments
---
