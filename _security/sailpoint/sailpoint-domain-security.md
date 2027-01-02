---
api_specs:
- filename: sailpoint-access-profiles-api-openapi.yml
  format: yaml
  label: SailPoint Access Profiles API
  slug: sailpoint-access-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sailpoint/openapi/sailpoint-access-profiles-api-openapi.yml
- filename: sailpoint-certifications-api-openapi.yml
  format: yaml
  label: SailPoint Certifications API
  slug: sailpoint-certifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sailpoint/openapi/sailpoint-certifications-api-openapi.yml
- filename: sailpoint-identities-api-openapi.yml
  format: yaml
  label: SailPoint Identities API
  slug: sailpoint-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sailpoint/openapi/sailpoint-identities-api-openapi.yml
- filename: sailpoint-roles-api-openapi.yml
  format: yaml
  label: SailPoint Roles API
  slug: sailpoint-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sailpoint/openapi/sailpoint-roles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sailpoint.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - slack
  - stripe
hosts:
- cert_expires: Jan 25 14:34:04 2027 GMT
  host: www.sailpoint.com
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
- cert_expires: Feb  3 17:23:34 2027 GMT
  host: developer.sailpoint.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SailPoint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SailPoint, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SailPoint
provider_slug: sailpoint
slug: sailpoint-domain-security
source_filename: sailpoint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sailpoint.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:34:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.sailpoint.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 17:23:34 2027 GMT\n  hsts: false\ndomains:\n- domain: sailpoint.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - slack\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sailpoint/security/sailpoint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Access Governance
- Compliance
- Identity and Access Management
- Identity Security
- Security
---
