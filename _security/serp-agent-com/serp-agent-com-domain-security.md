---
api_specs:
- filename: serp-agent-com-accounts-api-openapi.yml
  format: yaml
  label: SERP Agent Accounts API
  slug: serp-agent-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-accounts-api-openapi.yml
- filename: serp-agent-com-api-keys-api-openapi.yml
  format: yaml
  label: SERP Agent API keys API
  slug: serp-agent-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-api-keys-api-openapi.yml
- filename: serp-agent-com-articles-api-openapi.yml
  format: yaml
  label: SERP Agent Articles API
  slug: serp-agent-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-articles-api-openapi.yml
- filename: serp-agent-com-audits-api-openapi.yml
  format: yaml
  label: SERP Agent Audits API
  slug: serp-agent-com-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-audits-api-openapi.yml
- filename: serp-agent-com-billing-api-openapi.yml
  format: yaml
  label: SERP Agent Billing API
  slug: serp-agent-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-billing-api-openapi.yml
- filename: serp-agent-com-conversions-api-openapi.yml
  format: yaml
  label: SERP Agent Conversions API
  slug: serp-agent-com-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-conversions-api-openapi.yml
- filename: serp-agent-com-plans-api-openapi.yml
  format: yaml
  label: SERP Agent Plans API
  slug: serp-agent-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-plans-api-openapi.yml
- filename: serp-agent-com-projects-api-openapi.yml
  format: yaml
  label: SERP Agent Projects API
  slug: serp-agent-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-projects-api-openapi.yml
- filename: serp-agent-com-webhooks-api-openapi.yml
  format: yaml
  label: SERP Agent Webhooks API
  slug: serp-agent-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-webhooks-api-openapi.yml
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
  domain: serp-agent.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 09:54:52 2027 GMT
  host: serp-agent.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SERP Agent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SERP Agent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SERP Agent
provider_slug: serp-agent-com
slug: serp-agent-com-domain-security
source_filename: serp-agent-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serp-agent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:54:52 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: serp-agent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serp-agent-com/security/serp-agent-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- Automation
- Marketing
- Artificial Intelligence
- Software-as-a-Service
---
