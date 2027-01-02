---
api_specs:
- filename: thesaraslist-com-companyendpoints-api-openapi.yml
  format: yaml
  label: Sara's List Company Endpoints API
  slug: thesaraslist-com-companyendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesaraslist-com/openapi/thesaraslist-com-companyendpoints-api-openapi.yml
- filename: thesaraslist-com-jobendpoints-api-openapi.yml
  format: yaml
  label: Sara's List Job Endpoints API
  slug: thesaraslist-com-jobendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesaraslist-com/openapi/thesaraslist-com-jobendpoints-api-openapi.yml
- filename: thesaraslist-com-metaendpoints-api-openapi.yml
  format: yaml
  label: Sara's List Meta Endpoints API
  slug: thesaraslist-com-metaendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesaraslist-com/openapi/thesaraslist-com-metaendpoints-api-openapi.yml
- filename: thesaraslist-com-saraslist-web-api-openapi.yml
  format: yaml
  label: Sara's List Saras List.Web API
  slug: thesaraslist-com-saraslist-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesaraslist-com/openapi/thesaraslist-com-saraslist-web-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thesaraslist.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 16:32:00 2027 GMT
  host: thesaraslist.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sara's List Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sara''s List, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sara's List
provider_slug: thesaraslist-com
slug: thesaraslist-com-domain-security
source_filename: thesaraslist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thesaraslist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 16:32:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thesaraslist.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thesaraslist-com/security/thesaraslist-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Job Board
- Startup Jobs
- Equity Compensation
- Remote Jobs
---
