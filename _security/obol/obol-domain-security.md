---
api_specs:
- filename: obol-address-api-openapi.yml
  format: yaml
  label: Obol Address API
  slug: obol-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-address-api-openapi.yml
- filename: obol-cluster-definition-api-openapi.yml
  format: yaml
  label: Obol Cluster Definition API
  slug: obol-cluster-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-cluster-definition-api-openapi.yml
- filename: obol-cluster-effectiveness-api-openapi.yml
  format: yaml
  label: Obol Cluster Effectiveness API
  slug: obol-cluster-effectiveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-cluster-effectiveness-api-openapi.yml
- filename: obol-cluster-lock-api-openapi.yml
  format: yaml
  label: Obol Cluster Lock API
  slug: obol-cluster-lock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-cluster-lock-api-openapi.yml
- filename: obol-deposit-data-api-openapi.yml
  format: yaml
  label: Obol Deposit Data API
  slug: obol-deposit-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-deposit-data-api-openapi.yml
- filename: obol-dv-exit-api-openapi.yml
  format: yaml
  label: Obol DV Exit API
  slug: obol-dv-exit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-dv-exit-api-openapi.yml
- filename: obol-dv-migrate-api-openapi.yml
  format: yaml
  label: Obol DV Migrate API
  slug: obol-dv-migrate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-dv-migrate-api-openapi.yml
- filename: obol-fee-recipient-api-openapi.yml
  format: yaml
  label: Obol Fee Recipient API
  slug: obol-fee-recipient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-fee-recipient-api-openapi.yml
- filename: obol-metrics-api-openapi.yml
  format: yaml
  label: Obol Metrics API
  slug: obol-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-metrics-api-openapi.yml
- filename: obol-owr-information-api-openapi.yml
  format: yaml
  label: Obol OWR Information API
  slug: obol-owr-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-owr-information-api-openapi.yml
- filename: obol-positions-api-openapi.yml
  format: yaml
  label: Obol Positions API
  slug: obol-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-positions-api-openapi.yml
- filename: obol-state-api-openapi.yml
  format: yaml
  label: Obol State API
  slug: obol-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-state-api-openapi.yml
- filename: obol-system-api-openapi.yml
  format: yaml
  label: Obol System API
  slug: obol-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-system-api-openapi.yml
- filename: obol-techne-credentials-api-openapi.yml
  format: yaml
  label: Obol Techne Credentials API
  slug: obol-techne-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-techne-credentials-api-openapi.yml
- filename: obol-terms-and-conditions-api-openapi.yml
  format: yaml
  label: Obol Terms And Conditions API
  slug: obol-terms-and-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-terms-and-conditions-api-openapi.yml
- filename: obol-test-api-openapi.yml
  format: yaml
  label: Obol Test API
  slug: obol-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-test-api-openapi.yml
- filename: obol-tvs-api-openapi.yml
  format: yaml
  label: Obol Tvs API
  slug: obol-tvs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-tvs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: obol.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: obol.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  3 11:37:51 2027 GMT
  host: obol.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 15:17:40 2027 GMT
  host: docs.obol.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 21:15:24 2027 GMT
  host: api.obol.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Obol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Obol, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Obol
provider_slug: obol
slug: obol-domain-security
source_filename: obol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: obol.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:37:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.obol.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 15:17:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.obol.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:15:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: obol.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: obol.tech\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/obol/security/obol-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Ethereum
- Staking
- Distributed Validators
- Blockchain Infrastructure
- Web3
---
