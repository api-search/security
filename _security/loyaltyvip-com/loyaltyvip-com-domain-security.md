---
api_specs:
- filename: loyaltyvip-com-account-api-openapi.yml
  format: yaml
  label: LoyaltyVIP Account API
  slug: loyaltyvip-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltyvip-com/openapi/loyaltyvip-com-account-api-openapi.yml
- filename: loyaltyvip-com-directory-api-openapi.yml
  format: yaml
  label: LoyaltyVIP Directory API
  slug: loyaltyvip-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltyvip-com/openapi/loyaltyvip-com-directory-api-openapi.yml
- filename: loyaltyvip-com-features-api-openapi.yml
  format: yaml
  label: LoyaltyVIP Features API
  slug: loyaltyvip-com-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltyvip-com/openapi/loyaltyvip-com-features-api-openapi.yml
- filename: loyaltyvip-com-player-api-api-openapi.yml
  format: yaml
  label: LoyaltyVIP Player API
  slug: loyaltyvip-com-player-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyaltyvip-com/openapi/loyaltyvip-com-player-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loyaltyvip.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Apr 16 01:32:43 2027 GMT
  host: loyaltyvip.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  8 04:59:04 2027 GMT
  host: nbhagdwegk.execute-api.us-east-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LoyaltyVIP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LoyaltyVIP, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LoyaltyVIP
provider_slug: loyaltyvip-com
slug: loyaltyvip-com-domain-security
source_filename: loyaltyvip-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loyaltyvip.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 01:32:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: nbhagdwegk.execute-api.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 04:59:04 2027 GMT\n  hsts: null\ndomains:\n- domain: loyaltyvip.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loyaltyvip-com/security/loyaltyvip-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Casinos
- Player Intelligence
- Loyalty
- Data Analytics
- Gaming
---
