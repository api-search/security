---
api_specs:
- filename: rtx-analytics-api-openapi.yml
  format: yaml
  label: RTX Analytics API
  slug: rtx-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtx/openapi/rtx-analytics-api-openapi.yml
- filename: rtx-data-sources-api-openapi.yml
  format: yaml
  label: RTX Data Sources API
  slug: rtx-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtx/openapi/rtx-data-sources-api-openapi.yml
- filename: rtx-reports-api-openapi.yml
  format: yaml
  label: RTX Reports API
  slug: rtx-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtx/openapi/rtx-reports-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuemail "digicert.com"
  - 0 issuemail "sectigo.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rtx.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 11:24:34 2027 GMT
  host: www.rtx.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.rtx.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RTX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RTX, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: RTX
provider_slug: rtx
slug: rtx-domain-security
source_filename: rtx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rtx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:24:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.rtx.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rtx.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuemail \"digicert.com\"\n  - 0 issuemail \"sectigo.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rtx/security/rtx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Defense
- Aerospace
- Government
- Logistics
- Intelligence
- Military
---
