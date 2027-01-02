---
api_specs:
- filename: trusona-devices-api-openapi.yml
  format: yaml
  label: Trusona Devices API
  slug: trusona-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusona/openapi/trusona-devices-api-openapi.yml
- filename: trusona-documents-api-openapi.yml
  format: yaml
  label: Trusona Documents API
  slug: trusona-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusona/openapi/trusona-documents-api-openapi.yml
- filename: trusona-encrypted-verifications-api-openapi.yml
  format: yaml
  label: Trusona Encrypted Verifications API
  slug: trusona-encrypted-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusona/openapi/trusona-encrypted-verifications-api-openapi.yml
- filename: trusona-id-verifications-api-openapi.yml
  format: yaml
  label: Trusona ID Verifications API
  slug: trusona-id-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusona/openapi/trusona-id-verifications-api-openapi.yml
- filename: trusona-messages-api-openapi.yml
  format: yaml
  label: Trusona Messages API
  slug: trusona-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusona/openapi/trusona-messages-api-openapi.yml
- filename: trusona-risk-scores-api-openapi.yml
  format: yaml
  label: Trusona Risk Scores API
  slug: trusona-risk-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusona/openapi/trusona-risk-scores-api-openapi.yml
- filename: trusona-verifications-api-openapi.yml
  format: yaml
  label: Trusona Verifications API
  slug: trusona-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusona/openapi/trusona-verifications-api-openapi.yml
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
  domain: trusona.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trusona.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 18 09:33:42 2027 GMT
  host: www.trusona.com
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
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: idproof-cert.trusona.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 17 01:16:41 2027 GMT
  host: authcloud.trusona.net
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
name: Trusona Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trusona, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Trusona
provider_slug: trusona
slug: trusona-domain-security
source_filename: trusona-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trusona.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 09:33:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: idproof-cert.trusona.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: null\n- host: authcloud.trusona.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 01:16:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trusona.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: trusona.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trusona/security/trusona-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Authentication
- Identity
- Identity Verification
- Fraud Prevention
- Account Takeover
- Security
- Deepfake Detection
- Cybersecurity
- Agent Skills
---
