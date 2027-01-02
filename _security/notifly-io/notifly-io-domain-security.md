---
api_specs:
- filename: notifly-io-agents-api-openapi.yml
  format: yaml
  label: Notifly Agents API
  slug: notifly-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-agents-api-openapi.yml
- filename: notifly-io-channel-connections-api-openapi.yml
  format: yaml
  label: Notifly Channel Connections API
  slug: notifly-io-channel-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-channel-connections-api-openapi.yml
- filename: notifly-io-channel-endpoints-api-openapi.yml
  format: yaml
  label: Notifly Channel Endpoints API
  slug: notifly-io-channel-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-channel-endpoints-api-openapi.yml
- filename: notifly-io-contexts-api-openapi.yml
  format: yaml
  label: Notifly Contexts API
  slug: notifly-io-contexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-contexts-api-openapi.yml
- filename: notifly-io-environment-variables-api-openapi.yml
  format: yaml
  label: Notifly Environment Variables API
  slug: notifly-io-environment-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-environment-variables-api-openapi.yml
- filename: notifly-io-environments-api-openapi.yml
  format: yaml
  label: Notifly Environments API
  slug: notifly-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-environments-api-openapi.yml
- filename: notifly-io-events-api-openapi.yml
  format: yaml
  label: Notifly Events API
  slug: notifly-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-events-api-openapi.yml
- filename: notifly-io-integrations-api-openapi.yml
  format: yaml
  label: Notifly Integrations API
  slug: notifly-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-integrations-api-openapi.yml
- filename: notifly-io-layouts-api-openapi.yml
  format: yaml
  label: Notifly Layouts API
  slug: notifly-io-layouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-layouts-api-openapi.yml
- filename: notifly-io-messages-api-openapi.yml
  format: yaml
  label: Notifly Messages API
  slug: notifly-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-messages-api-openapi.yml
- filename: notifly-io-notifications-api-openapi.yml
  format: yaml
  label: Notifly Notifications API
  slug: notifly-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-notifications-api-openapi.yml
- filename: notifly-io-subscribers-api-openapi.yml
  format: yaml
  label: Notifly Subscribers API
  slug: notifly-io-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-subscribers-api-openapi.yml
- filename: notifly-io-topics-api-openapi.yml
  format: yaml
  label: Notifly Topics API
  slug: notifly-io-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-topics-api-openapi.yml
- filename: notifly-io-webhooks-api-openapi.yml
  format: yaml
  label: Notifly Webhooks API
  slug: notifly-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-webhooks-api-openapi.yml
- filename: notifly-io-workflows-api-openapi.yml
  format: yaml
  label: Notifly Workflows API
  slug: notifly-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifly-io/openapi/notifly-io-workflows-api-openapi.yml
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
  domain: notifly.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  1 07:29:09 2027 GMT
  host: notifly.io
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  1 07:29:09 2027 GMT
  host: api.notifly.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Notifly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Notifly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Notifly
provider_slug: notifly-io
slug: notifly-io-domain-security
source_filename: notifly-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: notifly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:29:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.notifly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:29:09 2027 GMT\n  hsts: null\ndomains:\n- domain: notifly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/notifly-io/security/notifly-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Notification
- Messaging
- Multi-Channel
- Software-as-a-Service
---
