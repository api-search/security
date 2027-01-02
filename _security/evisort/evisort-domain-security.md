---
api_specs:
- filename: evisort-authentication-api-openapi.yml
  format: yaml
  label: Evisort Authentication API
  slug: evisort-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evisort/openapi/evisort-authentication-api-openapi.yml
- filename: evisort-documents-api-openapi.yml
  format: yaml
  label: Evisort Documents API
  slug: evisort-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evisort/openapi/evisort-documents-api-openapi.yml
- filename: evisort-fields-api-openapi.yml
  format: yaml
  label: Evisort Fields API
  slug: evisort-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evisort/openapi/evisort-fields-api-openapi.yml
- filename: evisort-search-api-openapi.yml
  format: yaml
  label: Evisort Search API
  slug: evisort-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evisort/openapi/evisort-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: evisort.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: www.evisort.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 13:32:07 2027 GMT
  host: documents.developers.evisort.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 07:14:52 2027 GMT
  host: api.evisort.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Evisort Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Evisort, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Evisort
provider_slug: evisort
slug: evisort-domain-security
source_filename: evisort-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.evisort.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: documents.developers.evisort.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 13:32:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.evisort.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 07:14:52 2027 GMT\n  hsts: null\ndomains:\n- domain: evisort.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\
  \n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evisort/security/evisort-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Contract Lifecycle Management
- Contract Intelligence
- Document AI
- Legal Tech
- Contract Management
---
