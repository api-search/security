---
api_specs:
- filename: inforcer-assessments-api-openapi.yml
  format: yaml
  label: Inforcer Assessments API
  slug: inforcer-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-assessments-api-openapi.yml
- filename: inforcer-audit-api-openapi.yml
  format: yaml
  label: Inforcer Audit API
  slug: inforcer-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-audit-api-openapi.yml
- filename: inforcer-reports-api-openapi.yml
  format: yaml
  label: Inforcer Reports API
  slug: inforcer-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-reports-api-openapi.yml
- filename: inforcer-tenants-api-openapi.yml
  format: yaml
  label: Inforcer Tenants API
  slug: inforcer-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-tenants-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inforcer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 27 00:10:37 2027 GMT
  host: www.inforcer.com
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
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: anz.inforcer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Inforcer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inforcer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Inforcer
provider_slug: inforcer
slug: inforcer-domain-security
source_filename: inforcer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inforcer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 00:10:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: anz.inforcer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: inforcer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inforcer/security/inforcer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- MSP
- Microsoft 365
- Security
- Artificial Intelligence
---
