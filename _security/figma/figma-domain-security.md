---
api_specs:
- filename: figma-files-api-openapi.yml
  format: yaml
  label: Figma Files API
  slug: figma-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-files-api-openapi.yml
- filename: figma-projects-api-openapi.yml
  format: yaml
  label: Figma Projects API
  slug: figma-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-projects-api-openapi.yml
- filename: figma-component-sets-api-openapi.yml
  format: yaml
  label: Figma Component Sets API
  slug: figma-component-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-component-sets-api-openapi.yml
- filename: figma-activity-logs-api-openapi.yml
  format: yaml
  label: Figma Activity Logs API
  slug: figma-activity-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-activity-logs-api-openapi.yml
- filename: figma-payments-api-openapi.yml
  format: yaml
  label: Figma Payments API
  slug: figma-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-payments-api-openapi.yml
- filename: figma-dev-resources-api-openapi.yml
  format: yaml
  label: Figma Dev Resources API
  slug: figma-dev-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-dev-resources-api-openapi.yml
- filename: figma-comments-api-openapi.yml
  format: yaml
  label: Figma Comments API
  slug: figma-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-comments-api-openapi.yml
- filename: figma-components-api-openapi.yml
  format: yaml
  label: Figma Components API
  slug: figma-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-components-api-openapi.yml
- filename: figma-library-analytics-api-openapi.yml
  format: yaml
  label: Figma Library Analytics API
  slug: figma-library-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-library-analytics-api-openapi.yml
- filename: figma-users-api-openapi.yml
  format: yaml
  label: Figma Users API
  slug: figma-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-users-api-openapi.yml
- filename: figma-ai-usage-api-openapi.yml
  format: yaml
  label: Figma AI Usage API
  slug: figma-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-ai-usage-api-openapi.yml
- filename: figma-comment-reactions-api-openapi.yml
  format: yaml
  label: Figma Comment Reactions API
  slug: figma-comment-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-comment-reactions-api-openapi.yml
- filename: figma-developer-logs-api-openapi.yml
  format: yaml
  label: Figma Developer Logs API
  slug: figma-developer-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-developer-logs-api-openapi.yml
- filename: figma-folders-api-openapi.yml
  format: yaml
  label: Figma Folders API
  slug: figma-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-folders-api-openapi.yml
- filename: figma-styles-api-openapi.yml
  format: yaml
  label: Figma Styles API
  slug: figma-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-styles-api-openapi.yml
- filename: figma-variables-api-openapi.yml
  format: yaml
  label: Figma Variables API
  slug: figma-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-variables-api-openapi.yml
- filename: figma-webhooks-api-openapi.yml
  format: yaml
  label: Figma Webhooks API
  slug: figma-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-webhooks-api-openapi.yml
- filename: figma-teams-api-openapi.yml
  format: yaml
  label: Figma Teams API
  slug: figma-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-teams-api-openapi.yml
- filename: figma-o-embed-api-openapi.yml
  format: yaml
  label: Figma o Embed API
  slug: figma-o-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-o-embed-api-openapi.yml
- filename: figma-keys-api-openapi.yml
  format: yaml
  label: Figma Keys API
  slug: figma-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figma/openapi/figma-keys-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security@figma.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: figma.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - notion
  - openai
  - postman
  - stripe
  - twilio
hosts:
- cert_expires: Jun 20 18:51:01 2027 GMT
  host: www.figma.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 20 18:51:01 2027 GMT
  host: developers.figma.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 18:51:01 2027 GMT
  host: api.figma.com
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
name: Figma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Figma, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Figma
provider_slug: figma
slug: figma-domain-security
source_filename: figma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.figma.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 18:51:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.figma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 18:51:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.figma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 18:51:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: figma.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security@figma.com\"\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/figma/security/figma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Collaboration
- Design
- Graphics
- Interfaces
- Prototypes
- Prototyping
- UI/UX
- Figma
---
