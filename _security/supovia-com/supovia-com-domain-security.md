---
api_specs:
- filename: supovia-com-batch-api-openapi.yml
  format: yaml
  label: Supovia Batch API
  slug: supovia-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-batch-api-openapi.yml
- filename: supovia-com-conversations-api-openapi.yml
  format: yaml
  label: Supovia Conversations API
  slug: supovia-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-conversations-api-openapi.yml
- filename: supovia-com-customers-api-openapi.yml
  format: yaml
  label: Supovia Customers API
  slug: supovia-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-customers-api-openapi.yml
- filename: supovia-com-documents-api-openapi.yml
  format: yaml
  label: Supovia Documents API
  slug: supovia-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-documents-api-openapi.yml
- filename: supovia-com-messages-api-openapi.yml
  format: yaml
  label: Supovia Messages API
  slug: supovia-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-messages-api-openapi.yml
- filename: supovia-com-sandbox-api-openapi.yml
  format: yaml
  label: Supovia Sandbox API
  slug: supovia-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-sandbox-api-openapi.yml
- filename: supovia-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Supovia Webhook subscriptions API
  slug: supovia-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-webhook-subscriptions-api-openapi.yml
- filename: supovia-com-websites-api-openapi.yml
  format: yaml
  label: Supovia Websites API
  slug: supovia-com-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supovia-com/openapi/supovia-com-websites-api-openapi.yml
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
  domain: supovia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: May 17 23:59:59 2027 GMT
  host: www.supovia.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 17 23:59:59 2027 GMT
  host: mcp.supovia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 17 23:59:59 2027 GMT
  host: api.supovia.com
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
name: Supovia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Supovia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Supovia
provider_slug: supovia-com
slug: supovia-com-domain-security
source_filename: supovia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.supovia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: false\n- host: mcp.supovia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: null\n- host: api.supovia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: supovia.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supovia-com/security/supovia-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Customer Service
- Live Chat
- Help Desk
- Shared Inbox
- AI Agents
- WhatsApp
- Webhook
- MCP
---
