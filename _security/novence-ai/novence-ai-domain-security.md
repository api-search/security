---
api_specs:
- filename: novence-ai-account-api-openapi.yml
  format: yaml
  label: Novence Account API
  slug: novence-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-account-api-openapi.yml
- filename: novence-ai-api-keys-api-openapi.yml
  format: yaml
  label: Novence Api Keys API
  slug: novence-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-api-keys-api-openapi.yml
- filename: novence-ai-auth-api-openapi.yml
  format: yaml
  label: Novence Auth API
  slug: novence-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-auth-api-openapi.yml
- filename: novence-ai-billing-api-openapi.yml
  format: yaml
  label: Novence Billing API
  slug: novence-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-billing-api-openapi.yml
- filename: novence-ai-bootstrap-api-openapi.yml
  format: yaml
  label: Novence Bootstrap API
  slug: novence-ai-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-bootstrap-api-openapi.yml
- filename: novence-ai-demo-api-openapi.yml
  format: yaml
  label: Novence Demo API
  slug: novence-ai-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-demo-api-openapi.yml
- filename: novence-ai-health-api-openapi.yml
  format: yaml
  label: Novence Health API
  slug: novence-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-health-api-openapi.yml
- filename: novence-ai-invites-api-openapi.yml
  format: yaml
  label: Novence Invites API
  slug: novence-ai-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-invites-api-openapi.yml
- filename: novence-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Novence Llms.txt API
  slug: novence-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-llms-txt-api-openapi.yml
- filename: novence-ai-openapi-yaml-api-openapi.yml
  format: yaml
  label: Novence Openapi.yaml API
  slug: novence-ai-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-openapi-yaml-api-openapi.yml
- filename: novence-ai-projects-api-openapi.yml
  format: yaml
  label: Novence Projects API
  slug: novence-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-projects-api-openapi.yml
- filename: novence-ai-public-api-openapi.yml
  format: yaml
  label: Novence Public API
  slug: novence-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-public-api-openapi.yml
- filename: novence-ai-publish-html-api-openapi.yml
  format: yaml
  label: Novence Publish Html API
  slug: novence-ai-publish-html-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novence-ai/openapi/novence-ai-publish-html-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: novence.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 20:00:31 2027 GMT
  host: novence.ai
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
- cert_expires: Feb 11 18:58:57 2027 GMT
  host: api.novence.ai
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
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Novence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Novence, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Novence
provider_slug: novence-ai
slug: novence-ai-domain-security
source_filename: novence-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: novence.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 20:00:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.novence.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:58:57 2027 GMT\n  hsts: false\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: novence.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/novence-ai/security/novence-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hosting
- Artificial Intelligence
- Websites
- Developer Tools
---
