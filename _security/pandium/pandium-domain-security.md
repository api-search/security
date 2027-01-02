---
api_specs:
- filename: pandium-connector-calls-api-openapi.yml
  format: yaml
  label: Pandium Connector Calls API
  slug: pandium-connector-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandium/openapi/pandium-connector-calls-api-openapi.yml
- filename: pandium-integrations-api-openapi.yml
  format: yaml
  label: Pandium Integrations API
  slug: pandium-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandium/openapi/pandium-integrations-api-openapi.yml
- filename: pandium-runs-api-openapi.yml
  format: yaml
  label: Pandium Runs API
  slug: pandium-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandium/openapi/pandium-runs-api-openapi.yml
- filename: pandium-tenant-metadata-api-openapi.yml
  format: yaml
  label: Pandium Tenant Metadata API
  slug: pandium-tenant-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandium/openapi/pandium-tenant-metadata-api-openapi.yml
- filename: pandium-tenants-api-openapi.yml
  format: yaml
  label: Pandium Tenants API
  slug: pandium-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandium/openapi/pandium-tenants-api-openapi.yml
- filename: pandium-builds-api-openapi.yml
  format: yaml
  label: Pandium Builds API
  slug: pandium-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandium/openapi/pandium-builds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pandium.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pandium.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 15:02:16 2027 GMT
  host: www.pandium.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 17:10:58 2027 GMT
  host: api.pandium.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 01:21:29 2027 GMT
  host: docs.pandium.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pandium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pandium, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pandium
provider_slug: pandium
slug: pandium-domain-security
source_filename: pandium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pandium.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:02:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pandium.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:10:58 2027 GMT\n  hsts: null\n- host: docs.pandium.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 01:21:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pandium.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pandium.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pandium/security/pandium-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- B2B
- Hub
- Integration
- Workflows
- iPaaS
---
