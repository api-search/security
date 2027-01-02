---
api_specs:
- filename: peakon-actions-api-openapi.yml
  format: yaml
  label: Peakon Actions API
  slug: peakon-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakon/openapi/peakon-actions-api-openapi.yml
- filename: peakon-answers-api-openapi.yml
  format: yaml
  label: Peakon Answers API
  slug: peakon-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakon/openapi/peakon-answers-api-openapi.yml
- filename: peakon-audits-api-openapi.yml
  format: yaml
  label: Peakon Audits API
  slug: peakon-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakon/openapi/peakon-audits-api-openapi.yml
- filename: peakon-authentication-api-openapi.yml
  format: yaml
  label: Peakon Authentication API
  slug: peakon-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakon/openapi/peakon-authentication-api-openapi.yml
- filename: peakon-employees-api-openapi.yml
  format: yaml
  label: Peakon Employees API
  slug: peakon-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakon/openapi/peakon-employees-api-openapi.yml
- filename: peakon-engagement-api-openapi.yml
  format: yaml
  label: Peakon Engagement API
  slug: peakon-engagement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakon/openapi/peakon-engagement-api-openapi.yml
- filename: peakon-scores-api-openapi.yml
  format: yaml
  label: Peakon Scores API
  slug: peakon-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakon/openapi/peakon-scores-api-openapi.yml
- filename: peakon-segments-api-openapi.yml
  format: yaml
  label: Peakon Segments API
  slug: peakon-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakon/openapi/peakon-segments-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: peakon.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Mar 10 02:55:48 2027 GMT
  host: www.peakon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 06:37:36 2027 GMT
  host: developer.peakon.com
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
- cert_expires: Mar 10 02:55:48 2027 GMT
  host: api.peakon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: Peakon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peakon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Peakon
provider_slug: peakon
slug: peakon-domain-security
source_filename: peakon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.peakon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 02:55:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.peakon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:37:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.peakon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 02:55:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: peakon.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\
  \n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peakon/security/peakon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software-as-a-Service
- Employee Engagement
- Employee Experience
- Human Resources
- Surveys
- People Analytics
- Workday
---
