---
api_specs:
- filename: kontomatik-aggregation-api-openapi.yml
  format: yaml
  label: Kontomatik Aggregation API
  slug: kontomatik-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-aggregation-api-openapi.yml
- filename: kontomatik-catalog-api-openapi.yml
  format: yaml
  label: Kontomatik Catalog API
  slug: kontomatik-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-catalog-api-openapi.yml
- filename: kontomatik-command-api-openapi.yml
  format: yaml
  label: Kontomatik Command API
  slug: kontomatik-command-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-command-api-openapi.yml
- filename: kontomatik-confirmations-api-openapi.yml
  format: yaml
  label: Kontomatik Confirmations API
  slug: kontomatik-confirmations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-confirmations-api-openapi.yml
- filename: kontomatik-features-api-openapi.yml
  format: yaml
  label: Kontomatik Features API
  slug: kontomatik-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-features-api-openapi.yml
- filename: kontomatik-income-api-openapi.yml
  format: yaml
  label: Kontomatik Income API
  slug: kontomatik-income-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-income-api-openapi.yml
- filename: kontomatik-labeling-api-openapi.yml
  format: yaml
  label: Kontomatik Labeling API
  slug: kontomatik-labeling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-labeling-api-openapi.yml
- filename: kontomatik-mock-api-openapi.yml
  format: yaml
  label: Kontomatik Mock API
  slug: kontomatik-mock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-mock-api-openapi.yml
- filename: kontomatik-owner-api-openapi.yml
  format: yaml
  label: Kontomatik Owner API
  slug: kontomatik-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-owner-api-openapi.yml
- filename: kontomatik-profile-api-openapi.yml
  format: yaml
  label: Kontomatik Profile API
  slug: kontomatik-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-profile-api-openapi.yml
- filename: kontomatik-reports-api-openapi.yml
  format: yaml
  label: Kontomatik Reports API
  slug: kontomatik-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-reports-api-openapi.yml
- filename: kontomatik-score-api-openapi.yml
  format: yaml
  label: Kontomatik Score API
  slug: kontomatik-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-score-api-openapi.yml
- filename: kontomatik-statements-api-openapi.yml
  format: yaml
  label: Kontomatik Statements API
  slug: kontomatik-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-statements-api-openapi.yml
- filename: kontomatik-summary-api-openapi.yml
  format: yaml
  label: Kontomatik Summary API
  slug: kontomatik-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-summary-api-openapi.yml
- filename: kontomatik-vendors-api-openapi.yml
  format: yaml
  label: Kontomatik Vendors API
  slug: kontomatik-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-vendors-api-openapi.yml
- filename: kontomatik-sign-in-api-openapi.yml
  format: yaml
  label: Kontomatik Sign In API
  slug: kontomatik-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontomatik/openapi/kontomatik-sign-in-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@kontomatik.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "elektronicznypodpis.pl"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kontomatik.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - google
  - microsoft
hosts:
- cert_expires: Mar  7 22:35:08 2027 GMT
  host: www.kontomatik.com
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
- cert_expires: Feb  4 01:05:39 2027 GMT
  host: kontomatik.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 17:58:17 2027 GMT
  host: developer.kontomatik.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kontomatik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kontomatik, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kontomatik
provider_slug: kontomatik
slug: kontomatik-domain-security
source_filename: kontomatik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kontomatik.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 22:35:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: kontomatik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 01:05:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.kontomatik.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 17:58:17 2027 GMT\n  hsts: false\ndomains:\n- domain: kontomatik.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@kontomatik.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"\
  elektronicznypodpis.pl\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kontomatik/security/kontomatik-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Open Banking
- PSD2
- AIS
- Bank Data Aggregation
- CEE
- KYC
- Credit Scoring
- Transaction Labeling
- PDF Parsing
---
