---
api_specs:
- filename: klanexai-com-api-key-api-openapi.yml
  format: yaml
  label: Klanex Api Key API
  slug: klanexai-com-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-api-key-api-openapi.yml
- filename: klanexai-com-auth-api-openapi.yml
  format: yaml
  label: Klanex Auth API
  slug: klanexai-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-auth-api-openapi.yml
- filename: klanexai-com-connections-api-openapi.yml
  format: yaml
  label: Klanex Connections API
  slug: klanexai-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-connections-api-openapi.yml
- filename: klanexai-com-dashboard-api-openapi.yml
  format: yaml
  label: Klanex Dashboard API
  slug: klanexai-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-dashboard-api-openapi.yml
- filename: klanexai-com-executions-api-openapi.yml
  format: yaml
  label: Klanex Executions API
  slug: klanexai-com-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-executions-api-openapi.yml
- filename: klanexai-com-healthz-api-openapi.yml
  format: yaml
  label: Klanex Healthz API
  slug: klanexai-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-healthz-api-openapi.yml
- filename: klanexai-com-integrations-api-openapi.yml
  format: yaml
  label: Klanex Integrations API
  slug: klanexai-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-integrations-api-openapi.yml
- filename: klanexai-com-openapi-yaml-api-openapi.yml
  format: yaml
  label: Klanex Openapi.yaml API
  slug: klanexai-com-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-openapi-yaml-api-openapi.yml
- filename: klanexai-com-replays-api-openapi.yml
  format: yaml
  label: Klanex Replays API
  slug: klanexai-com-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-replays-api-openapi.yml
- filename: klanexai-com-webhook-secret-api-openapi.yml
  format: yaml
  label: Klanex Webhook Secret API
  slug: klanexai-com-webhook-secret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klanexai-com/openapi/klanexai-com-webhook-secret-api-openapi.yml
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
  domain: klanexai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 09:59:08 2027 GMT
  host: klanexai.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.klanexai.com
  https: false
  https_record:
    present: false
- host: api.sandbox.klanexai.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Klanex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Klanex, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Klanex
provider_slug: klanexai-com
slug: klanexai-com-domain-security
source_filename: klanexai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: klanexai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:59:08 2027 GMT\n  hsts: false\n- host: api.klanexai.com\n  https_record:\n    present: false\n  https: false\n- host: api.sandbox.klanexai.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: klanexai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/klanexai-com/security/klanexai-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Execution
- Agents
- Integration
- Platform
---
