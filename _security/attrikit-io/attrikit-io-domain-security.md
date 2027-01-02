---
api_specs:
- filename: attrikit-io-api-keys-api-openapi.yml
  format: yaml
  label: AttriKit API keys API
  slug: attrikit-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-api-keys-api-openapi.yml
- filename: attrikit-io-apps-api-openapi.yml
  format: yaml
  label: AttriKit Apps API
  slug: attrikit-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-apps-api-openapi.yml
- filename: attrikit-io-decisions-api-openapi.yml
  format: yaml
  label: AttriKit Decisions API
  slug: attrikit-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-decisions-api-openapi.yml
- filename: attrikit-io-discovery-api-openapi.yml
  format: yaml
  label: AttriKit Discovery API
  slug: attrikit-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-discovery-api-openapi.yml
- filename: attrikit-io-exports-api-openapi.yml
  format: yaml
  label: AttriKit Exports API
  slug: attrikit-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-exports-api-openapi.yml
- filename: attrikit-io-identity-api-openapi.yml
  format: yaml
  label: AttriKit Identity API
  slug: attrikit-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-identity-api-openapi.yml
- filename: attrikit-io-integrations-api-openapi.yml
  format: yaml
  label: AttriKit Integrations API
  slug: attrikit-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-integrations-api-openapi.yml
- filename: attrikit-io-links-api-openapi.yml
  format: yaml
  label: AttriKit Links API
  slug: attrikit-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-links-api-openapi.yml
- filename: attrikit-io-reporting-api-openapi.yml
  format: yaml
  label: AttriKit Reporting API
  slug: attrikit-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-reporting-api-openapi.yml
- filename: attrikit-io-server-events-api-openapi.yml
  format: yaml
  label: AttriKit Server events API
  slug: attrikit-io-server-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-server-events-api-openapi.yml
- filename: attrikit-io-spend-api-openapi.yml
  format: yaml
  label: AttriKit Spend API
  slug: attrikit-io-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-spend-api-openapi.yml
- filename: attrikit-io-webhooks-api-openapi.yml
  format: yaml
  label: AttriKit Webhooks API
  slug: attrikit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-webhooks-api-openapi.yml
- filename: attrikit-io-workspace-api-openapi.yml
  format: yaml
  label: AttriKit Workspace API
  slug: attrikit-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: attrikit.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 15 14:32:29 2027 GMT
  host: attrikit.io
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AttriKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AttriKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AttriKit
provider_slug: attrikit-io
slug: attrikit-io-domain-security
source_filename: attrikit-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: attrikit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:32:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: attrikit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/attrikit-io/security/attrikit-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile Attribution
- Marketing Analytics
- Advertising
- iOS
- Android
- MCP
- Webhook
---
