---
api_specs:
- filename: testerarmy-groups-api-openapi.yml
  format: yaml
  label: Testerarmy Groups API
  slug: testerarmy-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testerarmy/openapi/testerarmy-groups-api-openapi.yml
- filename: testerarmy-projects-api-openapi.yml
  format: yaml
  label: Testerarmy Projects API
  slug: testerarmy-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testerarmy/openapi/testerarmy-projects-api-openapi.yml
- filename: testerarmy-test-runs-api-openapi.yml
  format: yaml
  label: Testerarmy Test Runs API
  slug: testerarmy-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testerarmy/openapi/testerarmy-test-runs-api-openapi.yml
- filename: testerarmy-tests-api-openapi.yml
  format: yaml
  label: Testerarmy Tests API
  slug: testerarmy-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testerarmy/openapi/testerarmy-tests-api-openapi.yml
- filename: testerarmy-webhooks-api-openapi.yml
  format: yaml
  label: Testerarmy Webhooks API
  slug: testerarmy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testerarmy/openapi/testerarmy-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tester.army
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 19:44:23 2027 GMT
  host: www.tester.army
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 01:50:13 2027 GMT
  host: docs.tester.army
  hsts: null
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
- cert_expires: Mar 17 00:34:06 2027 GMT
  host: tester.army
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Testerarmy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Testerarmy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Testerarmy
provider_slug: testerarmy
slug: testerarmy-domain-security
source_filename: testerarmy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tester.army\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:44:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.tester.army\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 01:50:13 2027 GMT\n  hsts: null\n- host: tester.army\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 00:34:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tester.army\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue\
  \ \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/testerarmy/security/testerarmy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- QA
- Software Testing
- Browser Automation
- AI Agents
- Developer Tools
- CI/CD
- End-to-End Testing
- Mobile Testing
---
