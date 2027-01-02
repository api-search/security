---
api_specs:
- filename: yivi-demo-issuance-api-openapi.yml
  format: yaml
  label: Yivi Demo Issuance API
  slug: yivi-demo-issuance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-demo-issuance-api-openapi.yml
- filename: yivi-environments-api-openapi.yml
  format: yaml
  label: Yivi Environments API
  slug: yivi-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-environments-api-openapi.yml
- filename: yivi-logout-api-openapi.yml
  format: yaml
  label: Yivi Logout API
  slug: yivi-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-logout-api-openapi.yml
- filename: yivi-organizations-api-openapi.yml
  format: yaml
  label: Yivi Organizations API
  slug: yivi-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-organizations-api-openapi.yml
- filename: yivi-profile-api-openapi.yml
  format: yaml
  label: Yivi Profile API
  slug: yivi-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-profile-api-openapi.yml
- filename: yivi-refreshtoken-api-openapi.yml
  format: yaml
  label: Yivi Refreshtoken API
  slug: yivi-refreshtoken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-refreshtoken-api-openapi.yml
- filename: yivi-session-api-openapi.yml
  format: yaml
  label: Yivi Session API
  slug: yivi-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-session-api-openapi.yml
- filename: yivi-token-api-openapi.yml
  format: yaml
  label: Yivi Token API
  slug: yivi-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-token-api-openapi.yml
- filename: yivi-trust-models-api-openapi.yml
  format: yaml
  label: Yivi Trust Models API
  slug: yivi-trust-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-trust-models-api-openapi.yml
- filename: yivi-yivi-api-openapi.yml
  format: yaml
  label: Yivi Yivi API
  slug: yivi-yivi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-yivi-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: yivi.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 01:22:47 2027 GMT
  host: yivi.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 04:26:46 2027 GMT
  host: docs.yivi.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 03:46:20 2027 GMT
  host: portal.yivi.app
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
name: Yivi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yivi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Yivi
provider_slug: yivi
slug: yivi-domain-security
source_filename: yivi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yivi.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 01:22:47 2027 GMT\n  hsts: false\n- host: docs.yivi.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:26:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: portal.yivi.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 03:46:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: yivi.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yivi/security/yivi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Digital Identity
- Identity Wallet
- Privacy
- Authentication
- Verifiable Credentials
- Self-Sovereign Identity
---
