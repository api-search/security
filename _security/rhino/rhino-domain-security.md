---
api_specs:
- filename: rhino-authentication-api-openapi.yml
  format: yaml
  label: Rhino Authentication API
  slug: rhino-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhino/openapi/rhino-authentication-api-openapi.yml
- filename: rhino-partnerapi-v2-test-resident-api-openapi.yml
  format: yaml
  label: Rhino Partner Api::V2::Test::Resident API
  slug: rhino-partnerapi-v2-test-resident-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhino/openapi/rhino-partnerapi-v2-test-resident-api-openapi.yml
- filename: rhino-partnerapi-v2-test-sayrhinouser-api-openapi.yml
  format: yaml
  label: Rhino Partner Api::V2::Test::Sayrhino User API
  slug: rhino-partnerapi-v2-test-sayrhinouser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhino/openapi/rhino-partnerapi-v2-test-sayrhinouser-api-openapi.yml
- filename: rhino-prospects-api-openapi.yml
  format: yaml
  label: Rhino Prospects API
  slug: rhino-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhino/openapi/rhino-prospects-api-openapi.yml
- filename: rhino-webhooks-api-openapi.yml
  format: yaml
  label: Rhino Webhooks API
  slug: rhino-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhino/openapi/rhino-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sayrhino.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - stripe
hosts:
- cert_expires: Jan 26 03:26:22 2027 GMT
  host: www.sayrhino.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: api.prod.sayrhino.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rhino Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rhino, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rhino
provider_slug: rhino
slug: rhino-domain-security
source_filename: rhino-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sayrhino.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:26:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.prod.sayrhino.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sayrhino.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rhino/security/rhino-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Insurtech
- Real Estate
- Property Management
- Rentals
- Security Deposits
- Renters Insurance
- Webhook
- Partner API
---
