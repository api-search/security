---
api_specs:
- filename: cloudsek-bulk-api-openapi.yml
  format: yaml
  label: Cloudsek Bulk API
  slug: cloudsek-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudsek/openapi/cloudsek-bulk-api-openapi.yml
- filename: cloudsek-comments-api-openapi.yml
  format: yaml
  label: Cloudsek Comments API
  slug: cloudsek-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudsek/openapi/cloudsek-comments-api-openapi.yml
- filename: cloudsek-events-api-openapi.yml
  format: yaml
  label: Cloudsek Events API
  slug: cloudsek-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudsek/openapi/cloudsek-events-api-openapi.yml
- filename: cloudsek-incidents-api-openapi.yml
  format: yaml
  label: Cloudsek Incidents API
  slug: cloudsek-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudsek/openapi/cloudsek-incidents-api-openapi.yml
- filename: cloudsek-jobs-api-openapi.yml
  format: yaml
  label: Cloudsek Jobs API
  slug: cloudsek-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudsek/openapi/cloudsek-jobs-api-openapi.yml
- filename: cloudsek-snapshot-api-openapi.yml
  format: yaml
  label: Cloudsek Snapshot API
  slug: cloudsek-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudsek/openapi/cloudsek-snapshot-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: cloudsek.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 10:54:55 2027 GMT
  host: www.cloudsek.com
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
- cert_expires: Jan 30 04:09:16 2027 GMT
  host: api.cloudsek.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cloudsek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloudsek, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cloudsek
provider_slug: cloudsek
slug: cloudsek-domain-security
source_filename: cloudsek-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudsek.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:54:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cloudsek.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:09:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cloudsek.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudsek/security/cloudsek-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Security
- Threat Intelligence
- Attack Path
- Predictive Analytics
- Cyber Risk
---
