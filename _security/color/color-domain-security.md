---
api_specs:
- filename: color-eligibility-api-openapi.yml
  format: yaml
  label: Color Eligibility API
  slug: color-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/color/openapi/color-eligibility-api-openapi.yml
- filename: color-populations-api-openapi.yml
  format: yaml
  label: Color Populations API
  slug: color-populations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/color/openapi/color-populations-api-openapi.yml
- filename: color-samples-api-openapi.yml
  format: yaml
  label: Color Samples API
  slug: color-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/color/openapi/color-samples-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:it-systems@color.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: color.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - dropbox
  - google
  - microsoft
  - openai
  - twilio
hosts:
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: www.color.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 03:02:47 2027 GMT
  host: docs.color.com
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
- cert_expires: Jun 16 03:29:44 2027 GMT
  host: api.color.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Color Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Color, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Color
provider_slug: color
slug: color-domain-security
source_filename: color-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.color.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.color.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:02:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.color.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 03:29:44 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: color.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 iodef \"mailto:it-systems@color.com\"\n  - 0 issue \"amazon.com\"\n \
  \ - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/color/security/color-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Healthcare
- Genomics
- Oncology
- Cancer Care
- Preventive Health
- Eligibility
- Virtual Care
- Diagnostics
- Laboratory
- Employee Benefits
---
