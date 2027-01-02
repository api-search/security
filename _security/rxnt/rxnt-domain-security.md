---
api_specs:
- filename: rxnt-authentication-api-openapi.yml
  format: yaml
  label: RXNT Authentication API
  slug: rxnt-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxnt/openapi/rxnt-authentication-api-openapi.yml
- filename: rxnt-clinical-data-api-openapi.yml
  format: yaml
  label: RXNT Clinical Data API
  slug: rxnt-clinical-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxnt/openapi/rxnt-clinical-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 idof "mailto:devops@rxnt.com"
  - 0 issue "amazon.com"
  - 0 issuewild "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rxnt.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Feb  6 17:29:06 2027 GMT
  host: www.rxnt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 01:17:00 2027 GMT
  host: app2.rxnt.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: RXNT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RXNT, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: RXNT
provider_slug: rxnt
slug: rxnt-domain-security
source_filename: rxnt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rxnt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:29:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app2.rxnt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:17:00 2027 GMT\n  hsts: null\ndomains:\n- domain: rxnt.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 idof \"mailto:devops@rxnt.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rxnt/security/rxnt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- Electronic Health Records
- e-Prescribing
- Clinical Data
- ONC Certified
- CCDS
- Medical Billing
- Practice Management
---
