---
api_specs:
- filename: ranla-ai-affiliates-api-openapi.yml
  format: yaml
  label: Ranla Affiliates API
  slug: ranla-ai-affiliates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-affiliates-api-openapi.yml
- filename: ranla-ai-automations-api-openapi.yml
  format: yaml
  label: Ranla Automations API
  slug: ranla-ai-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-automations-api-openapi.yml
- filename: ranla-ai-clilogin-api-openapi.yml
  format: yaml
  label: Ranla Cli Login API
  slug: ranla-ai-clilogin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-clilogin-api-openapi.yml
- filename: ranla-ai-contactlists-api-openapi.yml
  format: yaml
  label: Ranla Contact Lists API
  slug: ranla-ai-contactlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-contactlists-api-openapi.yml
- filename: ranla-ai-contacts-api-openapi.yml
  format: yaml
  label: Ranla Contacts API
  slug: ranla-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-contacts-api-openapi.yml
- filename: ranla-ai-conversions-api-openapi.yml
  format: yaml
  label: Ranla Conversions API
  slug: ranla-ai-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-conversions-api-openapi.yml
- filename: ranla-ai-deliverability-api-openapi.yml
  format: yaml
  label: Ranla Deliverability API
  slug: ranla-ai-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-deliverability-api-openapi.yml
- filename: ranla-ai-domains-api-openapi.yml
  format: yaml
  label: Ranla Domains API
  slug: ranla-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-domains-api-openapi.yml
- filename: ranla-ai-emails-api-openapi.yml
  format: yaml
  label: Ranla Emails API
  slug: ranla-ai-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-emails-api-openapi.yml
- filename: ranla-ai-events-api-openapi.yml
  format: yaml
  label: Ranla Events API
  slug: ranla-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-events-api-openapi.yml
- filename: ranla-ai-inbound-api-openapi.yml
  format: yaml
  label: Ranla Inbound API
  slug: ranla-ai-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-inbound-api-openapi.yml
- filename: ranla-ai-integrations-api-openapi.yml
  format: yaml
  label: Ranla Integrations API
  slug: ranla-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-integrations-api-openapi.yml
- filename: ranla-ai-ranlacommands-api-openapi.yml
  format: yaml
  label: Ranla Ranla Commands API
  slug: ranla-ai-ranlacommands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-ranlacommands-api-openapi.yml
- filename: ranla-ai-smtpcredentials-api-openapi.yml
  format: yaml
  label: Ranla Smtp Credentials API
  slug: ranla-ai-smtpcredentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-smtpcredentials-api-openapi.yml
- filename: ranla-ai-suppressions-api-openapi.yml
  format: yaml
  label: Ranla Suppressions API
  slug: ranla-ai-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-suppressions-api-openapi.yml
- filename: ranla-ai-templates-api-openapi.yml
  format: yaml
  label: Ranla Templates API
  slug: ranla-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-templates-api-openapi.yml
- filename: ranla-ai-webhooks-api-openapi.yml
  format: yaml
  label: Ranla Webhooks API
  slug: ranla-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-webhooks-api-openapi.yml
- filename: ranla-ai-api-keys-api-openapi.yml
  format: yaml
  label: Ranla API Keys API
  slug: ranla-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranla-ai/openapi/ranla-ai-api-keys-api-openapi.yml
description: ''
domains:
- caa:
  - ;; connection timed out; no servers could be reached
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: ranla.ai
  spf: true
hosts:
- cert_expires: Jan 14 03:50:17 2027 GMT
  host: ranla.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ranla Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ranla, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ranla
provider_slug: ranla-ai
slug: ranla-ai-domain-security
source_filename: ranla-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ranla.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 03:50:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ranla.ai\n  dnssec: false\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ranla-ai/security/ranla-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Marketing
- Growth
- Software-as-a-Service
- Automation
- Company
---
