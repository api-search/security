---
api_specs:
- filename: idnow-authentication-api-openapi.yml
  format: yaml
  label: IDnow Authentication API
  slug: idnow-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idnow/openapi/idnow-authentication-api-openapi.yml
- filename: idnow-identifications-api-openapi.yml
  format: yaml
  label: IDnow Identifications API
  slug: idnow-identifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idnow/openapi/idnow-identifications-api-openapi.yml
- filename: idnow-results-api-openapi.yml
  format: yaml
  label: IDnow Results API
  slug: idnow-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idnow/openapi/idnow-results-api-openapi.yml
- filename: idnow-videoident-api-openapi.yml
  format: yaml
  label: IDnow VideoIdent API
  slug: idnow-videoident-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idnow/openapi/idnow-videoident-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: idnow.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - atlassian
  - google
  - microsoft
  - miro
  - postman
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: idnow.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - microsoft
  - miro
  - postman
hosts:
- cert_expires: Jun  3 10:35:28 2027 GMT
  host: www.idnow.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 19:52:40 2027 GMT
  host: docs-videoident.idnow.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: gateway.idnow.de
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IDnow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IDnow, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: IDnow
provider_slug: idnow
slug: idnow-domain-security
source_filename: idnow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.idnow.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 10:35:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs-videoident.idnow.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:52:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gateway.idnow.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: idnow.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n\
  \  - atlassian\n  - google\n  - microsoft\n  - miro\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: idnow.de\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - microsoft\n  - miro\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/idnow/security/idnow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Identity Verification
- KYC
- Identity Proofing
- AML
- E-Signature
---
