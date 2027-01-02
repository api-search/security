---
api_specs:
- filename: scripthaul-com-openapi.json
  format: json
  label: ScriptHaul API
  slug: scripthaul-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-openapi.json
- filename: scripthaul-com-account-api-openapi.yml
  format: yaml
  label: scripthaul-com Account API
  slug: scripthaul-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-account-api-openapi.yml
- filename: scripthaul-com-authentication-api-openapi.yml
  format: yaml
  label: scripthaul-com Authentication API
  slug: scripthaul-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-authentication-api-openapi.yml
- filename: scripthaul-com-billing-api-openapi.yml
  format: yaml
  label: scripthaul-com Billing API
  slug: scripthaul-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-billing-api-openapi.yml
- filename: scripthaul-com-bulk-jobs-api-openapi.yml
  format: yaml
  label: scripthaul-com Bulk jobs API
  slug: scripthaul-com-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-bulk-jobs-api-openapi.yml
- filename: scripthaul-com-discovery-api-openapi.yml
  format: yaml
  label: scripthaul-com Discovery API
  slug: scripthaul-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-discovery-api-openapi.yml
- filename: scripthaul-com-keys-api-openapi.yml
  format: yaml
  label: scripthaul-com Keys API
  slug: scripthaul-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-keys-api-openapi.yml
- filename: scripthaul-com-library-api-openapi.yml
  format: yaml
  label: scripthaul-com Library API
  slug: scripthaul-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-library-api-openapi.yml
- filename: scripthaul-com-monitors-api-openapi.yml
  format: yaml
  label: scripthaul-com Monitors API
  slug: scripthaul-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-monitors-api-openapi.yml
- filename: scripthaul-com-status-api-openapi.yml
  format: yaml
  label: scripthaul-com Status API
  slug: scripthaul-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-status-api-openapi.yml
- filename: scripthaul-com-transcripts-api-openapi.yml
  format: yaml
  label: scripthaul-com Transcripts API
  slug: scripthaul-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-transcripts-api-openapi.yml
- filename: scripthaul-com-videos-api-openapi.yml
  format: yaml
  label: scripthaul-com Videos API
  slug: scripthaul-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-videos-api-openapi.yml
- filename: scripthaul-com-webhooks-api-openapi.yml
  format: yaml
  label: scripthaul-com Webhooks API
  slug: scripthaul-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scripthaul-com/openapi/scripthaul-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scripthaul.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 07:44:49 2027 GMT
  host: scripthaul.com
  hsts: true
  hsts_max_age: 86400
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
- cert_expires: Feb  1 07:44:49 2027 GMT
  host: api.scripthaul.com
  hsts: true
  hsts_max_age: 86400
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
name: scripthaul-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for scripthaul-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: scripthaul-com
provider_slug: scripthaul-com
slug: scripthaul-com-domain-security
source_filename: scripthaul-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scripthaul.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:44:49 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.scripthaul.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:44:49 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: scripthaul.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scripthaul-com/security/scripthaul-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- YouTube
- Transcripts
- Free
- Bulk
---
