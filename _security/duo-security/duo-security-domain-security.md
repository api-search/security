---
api_specs:
- filename: duo-security-bulk-api-openapi.yml
  format: yaml
  label: Duo Security Bulk API
  slug: duo-security-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duo-security/openapi/duo-security-bulk-api-openapi.yml
- filename: duo-security-bypass-codes-api-openapi.yml
  format: yaml
  label: Duo Security Bypass Codes API
  slug: duo-security-bypass-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duo-security/openapi/duo-security-bypass-codes-api-openapi.yml
- filename: duo-security-groups-api-openapi.yml
  format: yaml
  label: Duo Security Groups API
  slug: duo-security-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duo-security/openapi/duo-security-groups-api-openapi.yml
- filename: duo-security-phones-api-openapi.yml
  format: yaml
  label: Duo Security Phones API
  slug: duo-security-phones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duo-security/openapi/duo-security-phones-api-openapi.yml
- filename: duo-security-tokens-api-openapi.yml
  format: yaml
  label: Duo Security Tokens API
  slug: duo-security-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duo-security/openapi/duo-security-tokens-api-openapi.yml
- filename: duo-security-users-api-openapi.yml
  format: yaml
  label: Duo Security Users API
  slug: duo-security-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duo-security/openapi/duo-security-users-api-openapi.yml
- filename: duo-security-webauthn-api-openapi.yml
  format: yaml
  label: Duo Security WebAuthn API
  slug: duo-security-webauthn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duo-security/openapi/duo-security-webauthn-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: duo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "starfieldtech.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: duosecurity.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Jun  4 15:40:05 2027 GMT
  host: duo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: api-xxxxxxxx.duosecurity.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Duo Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Duo Security, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Duo Security
provider_slug: duo-security
slug: duo-security-domain-security
source_filename: duo-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: duo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 15:40:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-xxxxxxxx.duosecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: duo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: duosecurity.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"starfieldtech.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/duo-security/security/duo-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- MFA
- Zero Trust
- Identity
- Identity Federation
- Security
- Multi-Factor Authentication
- Identity and Access Management
- Cloud Services
- Enterprise
---
