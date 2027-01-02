---
api_specs:
- filename: roar-ai-com-account-api-openapi.yml
  format: yaml
  label: Roar AI Account API
  slug: roar-ai-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-account-api-openapi.yml
- filename: roar-ai-com-app-data-api-openapi.yml
  format: yaml
  label: Roar AI App data API
  slug: roar-ai-com-app-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-app-data-api-openapi.yml
- filename: roar-ai-com-apps-api-openapi.yml
  format: yaml
  label: Roar AI Apps API
  slug: roar-ai-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-apps-api-openapi.yml
- filename: roar-ai-com-assistant-api-openapi.yml
  format: yaml
  label: Roar AI Assistant API
  slug: roar-ai-com-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-assistant-api-openapi.yml
- filename: roar-ai-com-gateway-api-openapi.yml
  format: yaml
  label: Roar AI Gateway API
  slug: roar-ai-com-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-gateway-api-openapi.yml
- filename: roar-ai-com-keys-api-openapi.yml
  format: yaml
  label: Roar AI Keys API
  slug: roar-ai-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-keys-api-openapi.yml
- filename: roar-ai-com-projects-api-openapi.yml
  format: yaml
  label: Roar AI Projects API
  slug: roar-ai-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-projects-api-openapi.yml
- filename: roar-ai-com-tool-gateway-api-openapi.yml
  format: yaml
  label: Roar AI Tool gateway API
  slug: roar-ai-com-tool-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-tool-gateway-api-openapi.yml
- filename: roar-ai-com-usage-api-openapi.yml
  format: yaml
  label: Roar AI Usage API
  slug: roar-ai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-usage-api-openapi.yml
- filename: roar-ai-com-webhooks-api-openapi.yml
  format: yaml
  label: Roar AI Webhooks API
  slug: roar-ai-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: roar-ai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Mar  4 10:22:28 2027 GMT
  host: roar-ai.com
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
- cert_expires: Mar  4 10:22:28 2027 GMT
  host: api.roar-ai.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Roar AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roar AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Roar AI
provider_slug: roar-ai-com
slug: roar-ai-com-domain-security
source_filename: roar-ai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roar-ai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:22:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.roar-ai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:22:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: roar-ai.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roar-ai-com/security/roar-ai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Platform
- Cloud
- Hosting
- Models
---
