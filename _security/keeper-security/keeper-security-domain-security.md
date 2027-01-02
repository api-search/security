---
api_specs:
- filename: keeper-security-bi-api-api-openapi.yml
  format: yaml
  label: Keeper Security Bi API
  slug: keeper-security-bi-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keeper-security/openapi/keeper-security-bi-api-api-openapi.yml
- filename: keeper-security-health-api-openapi.yml
  format: yaml
  label: Keeper Security Health API
  slug: keeper-security-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keeper-security/openapi/keeper-security-health-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "starfieldtech.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: keepersecurity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "starfieldtech.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: keeper.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: www.keepersecurity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 22:36:29 2027 GMT
  host: docs.keeper.io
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
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: keepersecurity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Keeper Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Keeper Security, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: Keeper Security
provider_slug: keeper-security
slug: keeper-security-domain-security
source_filename: keeper-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.keepersecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.keeper.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 22:36:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: keepersecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: keepersecurity.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"starfieldtech.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: keeper.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"starfieldtech.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keeper-security/security/keeper-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cybersecurity
- Secrets Management
- Password Manager
- Privileged Access Management
- Zero Knowledge
- Security
- SDK
---
