---
api_specs:
- filename: apptentive-experimental-api-openapi.yml
  format: yaml
  label: Apptentive Experimental API
  slug: apptentive-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apptentive/openapi/apptentive-experimental-api-openapi.yml
- filename: apptentive-info-api-openapi.yml
  format: yaml
  label: Apptentive Info API
  slug: apptentive-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apptentive/openapi/apptentive-info-api-openapi.yml
- filename: apptentive-metrics-api-openapi.yml
  format: yaml
  label: Apptentive Metrics API
  slug: apptentive-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apptentive/openapi/apptentive-metrics-api-openapi.yml
- filename: apptentive-raw-api-openapi.yml
  format: yaml
  label: Apptentive Raw API
  slug: apptentive-raw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apptentive/openapi/apptentive-raw-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "globalsign.com"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:engineering@apptentive.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apptentive.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alchemer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Jan 31 12:16:00 2027 GMT
  host: apptentive.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 00:06:08 2027 GMT
  host: help.alchemer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 18:51:29 2027 GMT
  host: data.apptentive.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apptentive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apptentive, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Apptentive
provider_slug: apptentive
slug: apptentive-domain-security
source_filename: apptentive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apptentive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 12:16:00 2027 GMT\n  hsts: false\n- host: help.alchemer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:06:08 2027 GMT\n  hsts: null\n- host: data.apptentive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:51:29 2027 GMT\n  hsts: null\ndomains:\n- domain: apptentive.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 iodef \"mailto:engineering@apptentive.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n- domain: alchemer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apptentive/security/apptentive-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Enterprise
- Mobile
- Customer Feedback
- Surveys
- Analytics
- Customer Engagement
- Voice of Customer
---
