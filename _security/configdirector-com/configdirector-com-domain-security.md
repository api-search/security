---
api_specs:
- filename: configdirector-com-api-tokens-api-openapi.yml
  format: yaml
  label: ConfigDirector API tokens API
  slug: configdirector-com-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configdirector-com/openapi/configdirector-com-api-tokens-api-openapi.yml
- filename: configdirector-com-configs-api-openapi.yml
  format: yaml
  label: ConfigDirector Configs API
  slug: configdirector-com-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configdirector-com/openapi/configdirector-com-configs-api-openapi.yml
- filename: configdirector-com-discovery-api-openapi.yml
  format: yaml
  label: ConfigDirector Discovery API
  slug: configdirector-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configdirector-com/openapi/configdirector-com-discovery-api-openapi.yml
- filename: configdirector-com-documentation-api-openapi.yml
  format: yaml
  label: ConfigDirector Documentation API
  slug: configdirector-com-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configdirector-com/openapi/configdirector-com-documentation-api-openapi.yml
- filename: configdirector-com-environments-api-openapi.yml
  format: yaml
  label: ConfigDirector Environments API
  slug: configdirector-com-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configdirector-com/openapi/configdirector-com-environments-api-openapi.yml
- filename: configdirector-com-projects-api-openapi.yml
  format: yaml
  label: ConfigDirector Projects API
  slug: configdirector-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configdirector-com/openapi/configdirector-com-projects-api-openapi.yml
- filename: configdirector-com-scanned-repositories-api-openapi.yml
  format: yaml
  label: ConfigDirector Scanned repositories API
  slug: configdirector-com-scanned-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configdirector-com/openapi/configdirector-com-scanned-repositories-api-openapi.yml
- filename: configdirector-com-segments-api-openapi.yml
  format: yaml
  label: ConfigDirector Segments API
  slug: configdirector-com-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configdirector-com/openapi/configdirector-com-segments-api-openapi.yml
- filename: configdirector-com-tags-api-openapi.yml
  format: yaml
  label: ConfigDirector Tags API
  slug: configdirector-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configdirector-com/openapi/configdirector-com-tags-api-openapi.yml
- filename: configdirector-com-webhooks-api-openapi.yml
  format: yaml
  label: ConfigDirector Webhooks API
  slug: configdirector-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configdirector-com/openapi/configdirector-com-webhooks-api-openapi.yml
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
  domain: configdirector.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 08:43:52 2027 GMT
  host: www.configdirector.com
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
- cert_expires: Feb  9 00:05:04 2027 GMT
  host: docs.configdirector.com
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
- cert_expires: Jan 23 15:37:15 2027 GMT
  host: api.configdirector.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ConfigDirector Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ConfigDirector, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ConfigDirector
provider_slug: configdirector-com
slug: configdirector-com-domain-security
source_filename: configdirector-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.configdirector.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:43:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.configdirector.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:05:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.configdirector.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:37:15 2027 GMT\n  hsts: null\ndomains:\n- domain: configdirector.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/configdirector-com/security/configdirector-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Feature Flags
- Remote Configuration
- Configuration Management
- Developer Tools
- OpenFeature
- SDK
- MCP
---
