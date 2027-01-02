---
api_specs:
- filename: 73-strings-asset-info-api-openapi.yml
  format: yaml
  label: 73 Strings Asset Info API
  slug: 73-strings-asset-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/73-strings/openapi/73-strings-asset-info-api-openapi.yml
- filename: 73-strings-documents-api-openapi.yml
  format: yaml
  label: 73 Strings Documents API
  slug: 73-strings-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/73-strings/openapi/73-strings-documents-api-openapi.yml
- filename: 73-strings-financial-data-api-openapi.yml
  format: yaml
  label: 73 Strings Financial Data API
  slug: 73-strings-financial-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/73-strings/openapi/73-strings-financial-data-api-openapi.yml
- filename: 73-strings-qualitative-data-api-openapi.yml
  format: yaml
  label: 73 Strings Qualitative Data API
  slug: 73-strings-qualitative-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/73-strings/openapi/73-strings-qualitative-data-api-openapi.yml
- filename: 73-strings-transaction-api-api-openapi.yml
  format: yaml
  label: 73 Strings Transaction API
  slug: 73-strings-transaction-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/73-strings/openapi/73-strings-transaction-api-api-openapi.yml
- filename: 73-strings-cap-table-api-openapi.yml
  format: yaml
  label: 73 Strings cap table API
  slug: 73-strings-cap-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/73-strings/openapi/73-strings-cap-table-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "letsencrypt.org,digicert.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: 73strings.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azure-api.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 21:40:22 2027 GMT
  host: www.73strings.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 09:24:03 2027 GMT
  host: api-accord-eut-73strings.developer.azure-api.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 09:24:03 2027 GMT
  host: api-accord-eut-73strings.azure-api.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 73 Strings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 73 Strings, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: 73 Strings
provider_slug: 73-strings
slug: 73-strings-domain-security
source_filename: 73-strings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.73strings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:40:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-accord-eut-73strings.developer.azure-api.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:24:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-accord-eut-73strings.azure-api.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:24:03 2027 GMT\n  hsts: null\ndomains:\n- domain: 73strings.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"letsencrypt.org,digicert.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: azure-api.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/73-strings/security/73-strings-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Private Markets
- Valuation
- Portfolio Monitoring
- Private Equity
- Private Credit
- Venture Capital
- Alternative Assets
- Financial Data
- Data Extraction
- Fintech
- Asset Management
- Azure API Management
---
