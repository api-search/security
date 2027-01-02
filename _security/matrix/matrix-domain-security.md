---
api_specs:
- filename: matrix-account-api-openapi.yml
  format: yaml
  label: Matrix Account API
  slug: matrix-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-account-api-openapi.yml
- filename: matrix-capabilities-api-openapi.yml
  format: yaml
  label: Matrix Capabilities API
  slug: matrix-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-capabilities-api-openapi.yml
- filename: matrix-createroom-api-openapi.yml
  format: yaml
  label: Matrix CreateRoom API
  slug: matrix-createroom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-createroom-api-openapi.yml
- filename: matrix-devices-api-openapi.yml
  format: yaml
  label: Matrix Devices API
  slug: matrix-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-devices-api-openapi.yml
- filename: matrix-directory-api-openapi.yml
  format: yaml
  label: Matrix Directory API
  slug: matrix-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-directory-api-openapi.yml
- filename: matrix-join-api-openapi.yml
  format: yaml
  label: Matrix Join API
  slug: matrix-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-join-api-openapi.yml
- filename: matrix-keys-api-openapi.yml
  format: yaml
  label: Matrix Keys API
  slug: matrix-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-keys-api-openapi.yml
- filename: matrix-login-api-openapi.yml
  format: yaml
  label: Matrix Login API
  slug: matrix-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-login-api-openapi.yml
- filename: matrix-logout-api-openapi.yml
  format: yaml
  label: Matrix Logout API
  slug: matrix-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-logout-api-openapi.yml
- filename: matrix-profile-api-openapi.yml
  format: yaml
  label: Matrix Profile API
  slug: matrix-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-profile-api-openapi.yml
- filename: matrix-publicrooms-api-openapi.yml
  format: yaml
  label: Matrix PublicRooms API
  slug: matrix-publicrooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-publicrooms-api-openapi.yml
- filename: matrix-refresh-api-openapi.yml
  format: yaml
  label: Matrix Refresh API
  slug: matrix-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-refresh-api-openapi.yml
- filename: matrix-register-api-openapi.yml
  format: yaml
  label: Matrix Register API
  slug: matrix-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-register-api-openapi.yml
- filename: matrix-rooms-api-openapi.yml
  format: yaml
  label: Matrix Rooms API
  slug: matrix-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-rooms-api-openapi.yml
- filename: matrix-sync-api-openapi.yml
  format: yaml
  label: Matrix Sync API
  slug: matrix-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matrix/openapi/matrix-sync-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: matrix.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 14:18:27 2027 GMT
  host: matrix.org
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
- cert_expires: Feb  1 22:11:57 2027 GMT
  host: spec.matrix.org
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Matrix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Matrix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Matrix
provider_slug: matrix
slug: matrix-domain-security
source_filename: matrix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: matrix.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 14:18:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: spec.matrix.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 22:11:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: matrix.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/matrix/security/matrix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- Decentralized
- Federated
- Open Standard
- Real-Time Communication
- VoIP
- Matrix
---
