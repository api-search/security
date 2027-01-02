---
api_specs:
- filename: steledger-com-addresses-api-openapi.yml
  format: yaml
  label: Steledger Addresses API
  slug: steledger-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-addresses-api-openapi.yml
- filename: steledger-com-auth-api-openapi.yml
  format: yaml
  label: Steledger Auth API
  slug: steledger-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-auth-api-openapi.yml
- filename: steledger-com-feedback-api-openapi.yml
  format: yaml
  label: Steledger Feedback API
  slug: steledger-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-feedback-api-openapi.yml
- filename: steledger-com-healthz-api-openapi.yml
  format: yaml
  label: Steledger Healthz API
  slug: steledger-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-healthz-api-openapi.yml
- filename: steledger-com-history-api-openapi.yml
  format: yaml
  label: Steledger History API
  slug: steledger-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-history-api-openapi.yml
- filename: steledger-com-info-api-openapi.yml
  format: yaml
  label: Steledger Info API
  slug: steledger-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-info-api-openapi.yml
- filename: steledger-com-me-api-openapi.yml
  format: yaml
  label: Steledger Me API
  slug: steledger-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-me-api-openapi.yml
- filename: steledger-com-nvs-api-openapi.yml
  format: yaml
  label: Steledger Nvs API
  slug: steledger-com-nvs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-nvs-api-openapi.yml
- filename: steledger-com-records-api-openapi.yml
  format: yaml
  label: Steledger Records API
  slug: steledger-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-records-api-openapi.yml
- filename: steledger-com-stats-api-openapi.yml
  format: yaml
  label: Steledger Stats API
  slug: steledger-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-stats-api-openapi.yml
- filename: steledger-com-status-api-openapi.yml
  format: yaml
  label: Steledger Status API
  slug: steledger-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-status-api-openapi.yml
- filename: steledger-com-steledger-edge-api-openapi.yml
  format: yaml
  label: Steledger Steledger (edge) API
  slug: steledger-com-steledger-edge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-steledger-edge-api-openapi.yml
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
  domain: steledger.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 16:26:42 2027 GMT
  host: steledger.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 17 16:26:42 2027 GMT
  host: api.steledger.com
  hsts: true
  hsts_max_age: 15552000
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
name: Steledger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Steledger, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Steledger
provider_slug: steledger-com
slug: steledger-com-domain-security
source_filename: steledger-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: steledger.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:26:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.steledger.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:26:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: steledger.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/steledger-com/security/steledger-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Identity
- Blockchain
- Memory
- Emercoin
---
