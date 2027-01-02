---
api_specs:
- filename: mailsecuritytools-com-bulk-score-api-openapi.yml
  format: yaml
  label: Mail Security Tools Bulk Score API
  slug: mailsecuritytools-com-bulk-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsecuritytools-com/openapi/mailsecuritytools-com-bulk-score-api-openapi.yml
- filename: mailsecuritytools-com-email-check-api-openapi.yml
  format: yaml
  label: Mail Security Tools Email Check API
  slug: mailsecuritytools-com-email-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsecuritytools-com/openapi/mailsecuritytools-com-email-check-api-openapi.yml
- filename: mailsecuritytools-com-fix-plan-api-openapi.yml
  format: yaml
  label: Mail Security Tools Fix Plan API
  slug: mailsecuritytools-com-fix-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsecuritytools-com/openapi/mailsecuritytools-com-fix-plan-api-openapi.yml
- filename: mailsecuritytools-com-score-api-openapi.yml
  format: yaml
  label: Mail Security Tools Score API
  slug: mailsecuritytools-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsecuritytools-com/openapi/mailsecuritytools-com-score-api-openapi.yml
- filename: mailsecuritytools-com-watch-api-openapi.yml
  format: yaml
  label: Mail Security Tools Watch API
  slug: mailsecuritytools-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsecuritytools-com/openapi/mailsecuritytools-com-watch-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mailsecuritytools.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 20:27:02 2027 GMT
  host: mailsecuritytools.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 15:01:18 2027 GMT
  host: api.mailsecuritytools.com
  hsts: false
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
name: Mail Security Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mail Security Tools, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mail Security Tools
provider_slug: mailsecuritytools-com
slug: mailsecuritytools-com-domain-security
source_filename: mailsecuritytools-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mailsecuritytools.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 20:27:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mailsecuritytools.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:01:18 2027 GMT\n  hsts: false\ndomains:\n- domain: mailsecuritytools.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailsecuritytools-com/security/mailsecuritytools-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Security
- Directory
- DMARC
- MSP
---
