---
api_specs:
- filename: argus-town-alerts-api-openapi.yml
  format: yaml
  label: argus-town Alerts API
  slug: argus-town-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argus-town/openapi/argus-town-alerts-api-openapi.yml
- filename: argus-town-connect-links-api-openapi.yml
  format: yaml
  label: argus-town Connect links API
  slug: argus-town-connect-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argus-town/openapi/argus-town-connect-links-api-openapi.yml
- filename: argus-town-connections-api-openapi.yml
  format: yaml
  label: argus-town Connections API
  slug: argus-town-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argus-town/openapi/argus-town-connections-api-openapi.yml
- filename: argus-town-events-api-openapi.yml
  format: yaml
  label: argus-town Events API
  slug: argus-town-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argus-town/openapi/argus-town-events-api-openapi.yml
- filename: argus-town-negotiated-pricing-api-openapi.yml
  format: yaml
  label: argus-town Negotiated pricing API
  slug: argus-town-negotiated-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argus-town/openapi/argus-town-negotiated-pricing-api-openapi.yml
- filename: argus-town-project-api-openapi.yml
  format: yaml
  label: argus-town Project API
  slug: argus-town-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argus-town/openapi/argus-town-project-api-openapi.yml
- filename: argus-town-providers-api-openapi.yml
  format: yaml
  label: argus-town Providers API
  slug: argus-town-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argus-town/openapi/argus-town-providers-api-openapi.yml
- filename: argus-town-spend-api-openapi.yml
  format: yaml
  label: argus-town Spend API
  slug: argus-town-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argus-town/openapi/argus-town-spend-api-openapi.yml
- filename: argus-town-start-api-openapi.yml
  format: yaml
  label: argus-town Start API
  slug: argus-town-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argus-town/openapi/argus-town-start-api-openapi.yml
- filename: argus-town-syncs-api-openapi.yml
  format: yaml
  label: argus-town Syncs API
  slug: argus-town-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argus-town/openapi/argus-town-syncs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: argus.town
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 02:04:38 2027 GMT
  host: argus.town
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
- cert_expires: Feb 12 19:17:48 2027 GMT
  host: api.argus.town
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
name: argus-town Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for argus-town, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: argus-town
provider_slug: argus-town
slug: argus-town-domain-security
source_filename: argus-town-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: argus.town\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 02:04:38 2027 GMT\n  hsts: false\n- host: api.argus.town\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 19:17:48 2027 GMT\n  hsts: false\ndomains:\n- domain: argus.town\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/argus-town/security/argus-town-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- API Monitoring
- Cost Management
- Developer Tools
- MCP
---
