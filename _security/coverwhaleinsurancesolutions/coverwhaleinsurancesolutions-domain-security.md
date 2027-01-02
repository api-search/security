---
api_specs:
- filename: coverwhaleinsurancesolutions-authentication-api-openapi.yml
  format: yaml
  label: Cover Whale Authentication API
  slug: coverwhaleinsurancesolutions-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coverwhaleinsurancesolutions/openapi/coverwhaleinsurancesolutions-authentication-api-openapi.yml
- filename: coverwhaleinsurancesolutions-binding-api-openapi.yml
  format: yaml
  label: Cover Whale Binding API
  slug: coverwhaleinsurancesolutions-binding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coverwhaleinsurancesolutions/openapi/coverwhaleinsurancesolutions-binding-api-openapi.yml
- filename: coverwhaleinsurancesolutions-policy-lifecycle-api-openapi.yml
  format: yaml
  label: Cover Whale Policy Lifecycle API
  slug: coverwhaleinsurancesolutions-policy-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coverwhaleinsurancesolutions/openapi/coverwhaleinsurancesolutions-policy-lifecycle-api-openapi.yml
- filename: coverwhaleinsurancesolutions-quoting-api-openapi.yml
  format: yaml
  label: Cover Whale Quoting API
  slug: coverwhaleinsurancesolutions-quoting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coverwhaleinsurancesolutions/openapi/coverwhaleinsurancesolutions-quoting-api-openapi.yml
- filename: coverwhaleinsurancesolutions-reference-data-api-openapi.yml
  format: yaml
  label: Cover Whale Reference Data API
  slug: coverwhaleinsurancesolutions-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coverwhaleinsurancesolutions/openapi/coverwhaleinsurancesolutions-reference-data-api-openapi.yml
- filename: coverwhaleinsurancesolutions-submission-data-api-openapi.yml
  format: yaml
  label: Cover Whale Submission Data API
  slug: coverwhaleinsurancesolutions-submission-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coverwhaleinsurancesolutions/openapi/coverwhaleinsurancesolutions-submission-data-api-openapi.yml
- filename: coverwhaleinsurancesolutions-submissions-api-openapi.yml
  format: yaml
  label: Cover Whale Submissions API
  slug: coverwhaleinsurancesolutions-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coverwhaleinsurancesolutions/openapi/coverwhaleinsurancesolutions-submissions-api-openapi.yml
- filename: coverwhaleinsurancesolutions-webhooks-api-openapi.yml
  format: yaml
  label: Cover Whale Webhooks API
  slug: coverwhaleinsurancesolutions-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coverwhaleinsurancesolutions/openapi/coverwhaleinsurancesolutions-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: coverwhale.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coverwhale.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 00:52:51 2027 GMT
  host: coverwhale.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 21:38:48 2027 GMT
  host: docs.coverwhale.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: api.coverwhale.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cover Whale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cover Whale, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Cover Whale
provider_slug: coverwhaleinsurancesolutions
slug: coverwhaleinsurancesolutions-domain-security
source_filename: coverwhaleinsurancesolutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coverwhale.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 00:52:51 2027 GMT\n  hsts: false\n- host: docs.coverwhale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 21:38:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.coverwhale.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: coverwhale.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n- domain: coverwhale.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coverwhaleinsurancesolutions/security/coverwhaleinsurancesolutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Insurance
- Commercial Auto Insurance
- Insurtech
- Underwriting
- Telematics
- Risk Management
- Fleet Safety
- Policy Lifecycle
- Webhook
- Company
---
