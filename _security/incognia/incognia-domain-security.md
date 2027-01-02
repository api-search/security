---
api_specs:
- filename: incognia-authentication-api-openapi.yml
  format: yaml
  label: Incognia Authentication API
  slug: incognia-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/incognia/openapi/incognia-authentication-api-openapi.yml
- filename: incognia-feedback-api-openapi.yml
  format: yaml
  label: Incognia Feedback API
  slug: incognia-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/incognia/openapi/incognia-feedback-api-openapi.yml
- filename: incognia-onboarding-api-openapi.yml
  format: yaml
  label: Incognia Onboarding API
  slug: incognia-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/incognia/openapi/incognia-onboarding-api-openapi.yml
- filename: incognia-transactions-api-openapi.yml
  format: yaml
  label: Incognia Transactions API
  slug: incognia-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/incognia/openapi/incognia-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: incognia.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 07:04:26 2027 GMT
  host: www.incognia.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jun 15 15:16:28 2027 GMT
  host: developer.incognia.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: api.incognia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Incognia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Incognia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Incognia
provider_slug: incognia
slug: incognia-domain-security
source_filename: incognia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.incognia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:04:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.incognia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 15:16:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.incognia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: incognia.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0\
  \ issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/incognia/security/incognia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cybersecurity
- Fraud Prevention
- Device Fingerprinting
- Location Identity
- Identity Verification
- Risk Assessment
- Authentication
- Fintech
---
