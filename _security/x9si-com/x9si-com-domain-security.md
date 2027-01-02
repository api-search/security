---
api_specs:
- filename: x9si-com-account-api-openapi.yml
  format: yaml
  label: X9 Account API
  slug: x9si-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-account-api-openapi.yml
- filename: x9si-com-daemon-api-openapi.yml
  format: yaml
  label: X9 Daemon API
  slug: x9si-com-daemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-daemon-api-openapi.yml
- filename: x9si-com-host-api-openapi.yml
  format: yaml
  label: X9 Host API
  slug: x9si-com-host-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-host-api-openapi.yml
- filename: x9si-com-market-api-openapi.yml
  format: yaml
  label: X9 Market API
  slug: x9si-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-market-api-openapi.yml
- filename: x9si-com-meta-api-openapi.yml
  format: yaml
  label: X9 Meta API
  slug: x9si-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-meta-api-openapi.yml
- filename: x9si-com-money-api-openapi.yml
  format: yaml
  label: X9 Money API
  slug: x9si-com-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-money-api-openapi.yml
- filename: x9si-com-renter-api-openapi.yml
  format: yaml
  label: X9 Renter API
  slug: x9si-com-renter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-renter-api-openapi.yml
- filename: x9si-com-web-api-openapi.yml
  format: yaml
  label: X9 Web API
  slug: x9si-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-web-api-openapi.yml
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
  domain: x9si.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 21:45:01 2027 GMT
  host: x9si.com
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
- cert_expires: Mar  7 21:45:01 2027 GMT
  host: prod-api.x9si.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: X9 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for X9, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: X9
provider_slug: x9si-com
slug: x9si-com-domain-security
source_filename: x9si-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: x9si.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:45:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: prod-api.x9si.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:45:01 2027 GMT\n  hsts: false\ndomains:\n- domain: x9si.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/x9si-com/security/x9si-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- GPU Marketplace
- AI Agents
- Billing
- Developer API
---
