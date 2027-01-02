---
api_specs:
- filename: wordis-bond-com-api-keys-api-openapi.yml
  format: yaml
  label: Word Is Bond API keys API
  slug: wordis-bond-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-api-keys-api-openapi.yml
- filename: wordis-bond-com-billing-api-openapi.yml
  format: yaml
  label: Word Is Bond Billing API
  slug: wordis-bond-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-billing-api-openapi.yml
- filename: wordis-bond-com-flows-api-openapi.yml
  format: yaml
  label: Word Is Bond Flows API
  slug: wordis-bond-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-flows-api-openapi.yml
- filename: wordis-bond-com-meta-api-openapi.yml
  format: yaml
  label: Word Is Bond Meta API
  slug: wordis-bond-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-meta-api-openapi.yml
- filename: wordis-bond-com-monitoring-api-openapi.yml
  format: yaml
  label: Word Is Bond Monitoring API
  slug: wordis-bond-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-monitoring-api-openapi.yml
- filename: wordis-bond-com-numbers-api-openapi.yml
  format: yaml
  label: Word Is Bond Numbers API
  slug: wordis-bond-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-numbers-api-openapi.yml
- filename: wordis-bond-com-outcome-api-openapi.yml
  format: yaml
  label: Word Is Bond Outcome API
  slug: wordis-bond-com-outcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-outcome-api-openapi.yml
- filename: wordis-bond-com-recording-api-openapi.yml
  format: yaml
  label: Word Is Bond Recording API
  slug: wordis-bond-com-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-recording-api-openapi.yml
- filename: wordis-bond-com-reports-api-openapi.yml
  format: yaml
  label: Word Is Bond Reports API
  slug: wordis-bond-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-reports-api-openapi.yml
- filename: wordis-bond-com-suites-api-openapi.yml
  format: yaml
  label: Word Is Bond Suites API
  slug: wordis-bond-com-suites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-suites-api-openapi.yml
- filename: wordis-bond-com-testing-api-openapi.yml
  format: yaml
  label: Word Is Bond Testing API
  slug: wordis-bond-com-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-testing-api-openapi.yml
- filename: wordis-bond-com-trends-api-openapi.yml
  format: yaml
  label: Word Is Bond Trends API
  slug: wordis-bond-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordis-bond-com/openapi/wordis-bond-com-trends-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wordis-bond.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 02:05:02 2027 GMT
  host: wordis-bond.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 05:47:25 2027 GMT
  host: api.wordis-bond.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Word Is Bond Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Word Is Bond, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Word Is Bond
provider_slug: wordis-bond-com
slug: wordis-bond-com-domain-security
source_filename: wordis-bond-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wordis-bond.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 02:05:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wordis-bond.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 05:47:25 2027 GMT\n  hsts: null\ndomains:\n- domain: wordis-bond.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wordis-bond-com/security/wordis-bond-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Voice
- Testing
- QA
- Contact Center
- IVR
---
