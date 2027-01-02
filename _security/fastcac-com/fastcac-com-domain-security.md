---
api_specs:
- filename: fastcac-com-account-api-openapi.yml
  format: yaml
  label: FastCAC Account API
  slug: fastcac-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-account-api-openapi.yml
- filename: fastcac-com-balance-api-openapi.yml
  format: yaml
  label: FastCAC Balance API
  slug: fastcac-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-balance-api-openapi.yml
- filename: fastcac-com-identities-api-openapi.yml
  format: yaml
  label: FastCAC Identities API
  slug: fastcac-com-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-identities-api-openapi.yml
- filename: fastcac-com-lookup-api-openapi.yml
  format: yaml
  label: FastCAC Lookup API
  slug: fastcac-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-lookup-api-openapi.yml
- filename: fastcac-com-monitoring-api-openapi.yml
  format: yaml
  label: FastCAC Monitoring API
  slug: fastcac-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-monitoring-api-openapi.yml
- filename: fastcac-com-names-api-openapi.yml
  format: yaml
  label: FastCAC Names API
  slug: fastcac-com-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-names-api-openapi.yml
- filename: fastcac-com-post-incorporation-api-openapi.yml
  format: yaml
  label: FastCAC Post Incorporation API
  slug: fastcac-com-post-incorporation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-post-incorporation-api-openapi.yml
- filename: fastcac-com-registrations-api-openapi.yml
  format: yaml
  label: FastCAC Registrations API
  slug: fastcac-com-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-registrations-api-openapi.yml
- filename: fastcac-com-test-helpers-api-openapi.yml
  format: yaml
  label: FastCAC Test helpers API
  slug: fastcac-com-test-helpers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-test-helpers-api-openapi.yml
- filename: fastcac-com-verification-api-openapi.yml
  format: yaml
  label: FastCAC Verification API
  slug: fastcac-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-verification-api-openapi.yml
- filename: fastcac-com-webhook-events-api-openapi.yml
  format: yaml
  label: FastCAC Webhook events API
  slug: fastcac-com-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-webhook-events-api-openapi.yml
- filename: fastcac-com-webhooks-api-openapi.yml
  format: yaml
  label: FastCAC Webhooks API
  slug: fastcac-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fastcac.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  1 23:45:51 2027 GMT
  host: fastcac.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FastCAC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FastCAC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FastCAC
provider_slug: fastcac-com
slug: fastcac-com-domain-security
source_filename: fastcac-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fastcac.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:45:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fastcac.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastcac-com/security/fastcac-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Business Registration
- Nigeria
- FinTech
- AI Assistant
---
