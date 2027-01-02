---
api_specs:
- filename: tryorcha-com-directory-sync-api-openapi.yml
  format: yaml
  label: Orcha Directory sync API
  slug: tryorcha-com-directory-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-directory-sync-api-openapi.yml
- filename: tryorcha-com-feedback-api-openapi.yml
  format: yaml
  label: Orcha Feedback API
  slug: tryorcha-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-feedback-api-openapi.yml
- filename: tryorcha-com-files-api-openapi.yml
  format: yaml
  label: Orcha Files API
  slug: tryorcha-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-files-api-openapi.yml
- filename: tryorcha-com-filesystem-api-openapi.yml
  format: yaml
  label: Orcha Filesystem API
  slug: tryorcha-com-filesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-filesystem-api-openapi.yml
- filename: tryorcha-com-folders-api-openapi.yml
  format: yaml
  label: Orcha Folders API
  slug: tryorcha-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-folders-api-openapi.yml
- filename: tryorcha-com-ingestion-api-openapi.yml
  format: yaml
  label: Orcha Ingestion API
  slug: tryorcha-com-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-ingestion-api-openapi.yml
- filename: tryorcha-com-memories-api-openapi.yml
  format: yaml
  label: Orcha Memories API
  slug: tryorcha-com-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-memories-api-openapi.yml
- filename: tryorcha-com-retrieval-api-openapi.yml
  format: yaml
  label: Orcha Retrieval API
  slug: tryorcha-com-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-retrieval-api-openapi.yml
- filename: tryorcha-com-structured-databases-api-openapi.yml
  format: yaml
  label: Orcha Structured databases API
  slug: tryorcha-com-structured-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-structured-databases-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tryorcha.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 23:12:36 2027 GMT
  host: tryorcha.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 04:03:26 2027 GMT
  host: www.tryorcha.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 05:38:13 2027 GMT
  host: app.tryorcha.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Orcha Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orcha, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Orcha
provider_slug: tryorcha-com
slug: tryorcha-com-domain-security
source_filename: tryorcha-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryorcha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:12:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.tryorcha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 04:03:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.tryorcha.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 05:38:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tryorcha.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryorcha-com/security/tryorcha-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Knowledge
- Collaboration
- Platform
- Context
---
