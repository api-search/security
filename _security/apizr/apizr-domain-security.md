---
api_specs:
- filename: apizr-apizr-api-api-openapi.yml
  format: yaml
  label: APIZR APIZR API
  slug: apizr-apizr-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apizr/openapi/apizr-apizr-api-api-openapi.yml
- filename: apizr-events-api-openapi.yml
  format: yaml
  label: APIZR Events API
  slug: apizr-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apizr/openapi/apizr-events-api-openapi.yml
- filename: apizr-flux-test-api-openapi.yml
  format: yaml
  label: APIZR Flux Test API
  slug: apizr-flux-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apizr/openapi/apizr-flux-test-api-openapi.yml
- filename: apizr-oauth-api-openapi.yml
  format: yaml
  label: APIZR OAuth API
  slug: apizr-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apizr/openapi/apizr-oauth-api-openapi.yml
- filename: apizr-order-api-openapi.yml
  format: yaml
  label: APIZR Order API
  slug: apizr-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apizr/openapi/apizr-order-api-openapi.yml
- filename: apizr-orders-api-openapi.yml
  format: yaml
  label: APIZR Orders API
  slug: apizr-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apizr/openapi/apizr-orders-api-openapi.yml
- filename: apizr-webhooks-api-openapi.yml
  format: yaml
  label: APIZR Webhooks API
  slug: apizr-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apizr/openapi/apizr-webhooks-api-openapi.yml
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
  domain: apizr.fr
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apizr.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 21:22:29 2027 GMT
  host: apizr.fr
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
- cert_expires: Feb 17 04:28:37 2027 GMT
  host: docs.ecosystem.apizr.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: auth.api.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: APIZR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APIZR, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: APIZR
provider_slug: apizr
slug: apizr-domain-security
source_filename: apizr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apizr.fr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:22:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ecosystem.apizr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 04:28:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: auth.api.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: apizr.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ apizr.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apizr/security/apizr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- iPaaS
- Artificial Intelligence
- Integration
- Automation
- French
---
