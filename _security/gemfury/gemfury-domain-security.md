---
api_specs:
- filename: gemfury-accounts-api-openapi.yml
  format: yaml
  label: Gemfury Accounts API
  slug: gemfury-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemfury/openapi/gemfury-accounts-api-openapi.yml
- filename: gemfury-members-api-openapi.yml
  format: yaml
  label: Gemfury Members API
  slug: gemfury-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemfury/openapi/gemfury-members-api-openapi.yml
- filename: gemfury-packages-api-openapi.yml
  format: yaml
  label: Gemfury Packages API
  slug: gemfury-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemfury/openapi/gemfury-packages-api-openapi.yml
- filename: gemfury-tokens-api-openapi.yml
  format: yaml
  label: Gemfury Tokens API
  slug: gemfury-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemfury/openapi/gemfury-tokens-api-openapi.yml
- filename: gemfury-versions-api-openapi.yml
  format: yaml
  label: Gemfury Versions API
  slug: gemfury-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemfury/openapi/gemfury-versions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gemfury.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fury.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 06:50:21 2027 GMT
  host: gemfury.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 11 23:59:59 2027 GMT
  host: api.fury.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Gemfury Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gemfury, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gemfury
provider_slug: gemfury
slug: gemfury-domain-security
source_filename: gemfury-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gemfury.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:50:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fury.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: gemfury.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fury.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gemfury/security/gemfury-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Package Repository
- Private Packages
- Gem
- npm
- PyPI
- Composer
- NuGet
- Go Modules
- Maven
- DEB
- RPM
- Bower
- Rust Crates
- Developer Tools
---
