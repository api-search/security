---
api_specs:
- filename: zeplin-authorization-api-openapi.yml
  format: yaml
  label: Zeplin Authorization API
  slug: zeplin-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-authorization-api-openapi.yml
- filename: zeplin-colors-api-openapi.yml
  format: yaml
  label: Zeplin Colors API
  slug: zeplin-colors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-colors-api-openapi.yml
- filename: zeplin-components-api-openapi.yml
  format: yaml
  label: Zeplin Components API
  slug: zeplin-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-components-api-openapi.yml
- filename: zeplin-connected-components-api-openapi.yml
  format: yaml
  label: Zeplin Connected Components API
  slug: zeplin-connected-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-connected-components-api-openapi.yml
- filename: zeplin-design-tokens-api-openapi.yml
  format: yaml
  label: Zeplin Design Tokens API
  slug: zeplin-design-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-design-tokens-api-openapi.yml
- filename: zeplin-flows-api-openapi.yml
  format: yaml
  label: Zeplin Flows API
  slug: zeplin-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-flows-api-openapi.yml
- filename: zeplin-notifications-api-openapi.yml
  format: yaml
  label: Zeplin Notifications API
  slug: zeplin-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-notifications-api-openapi.yml
- filename: zeplin-organizations-api-openapi.yml
  format: yaml
  label: Zeplin Organizations API
  slug: zeplin-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-organizations-api-openapi.yml
- filename: zeplin-projects-api-openapi.yml
  format: yaml
  label: Zeplin Projects API
  slug: zeplin-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-projects-api-openapi.yml
- filename: zeplin-screens-api-openapi.yml
  format: yaml
  label: Zeplin Screens API
  slug: zeplin-screens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-screens-api-openapi.yml
- filename: zeplin-spacing-api-openapi.yml
  format: yaml
  label: Zeplin Spacing API
  slug: zeplin-spacing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-spacing-api-openapi.yml
- filename: zeplin-styleguides-api-openapi.yml
  format: yaml
  label: Zeplin Styleguides API
  slug: zeplin-styleguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-styleguides-api-openapi.yml
- filename: zeplin-textstyles-api-openapi.yml
  format: yaml
  label: Zeplin TextStyles API
  slug: zeplin-textstyles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-textstyles-api-openapi.yml
- filename: zeplin-users-api-openapi.yml
  format: yaml
  label: Zeplin Users API
  slug: zeplin-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-users-api-openapi.yml
- filename: zeplin-variable-collections-api-openapi.yml
  format: yaml
  label: Zeplin Variable Collections API
  slug: zeplin-variable-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-variable-collections-api-openapi.yml
- filename: zeplin-webhooks-api-openapi.yml
  format: yaml
  label: Zeplin Webhooks API
  slug: zeplin-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeplin/openapi/zeplin-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zeplin.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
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
  domain: zeplin.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jul  3 00:00:22 2027 GMT
  host: zeplin.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 12:33:17 2027 GMT
  host: docs.zeplin.dev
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
- cert_expires: Jul  3 00:00:22 2027 GMT
  host: api.zeplin.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zeplin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zeplin, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zeplin
provider_slug: zeplin
slug: zeplin-domain-security
source_filename: zeplin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zeplin.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 00:00:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.zeplin.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:33:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.zeplin.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 00:00:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zeplin.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zeplin.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeplin/security/zeplin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Design
- Design Handoff
- Developer Tools
- Figma
- Sketch
- Adobe XD
- Style Guides
- Components
- Assets
- Webhook
---
