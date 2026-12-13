---
api_specs:
- filename: signvoy-com-agent-api-openapi.yml
  format: yaml
  label: Signvoy Agent API
  slug: signvoy-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-agent-api-openapi.yml
- filename: signvoy-com-api-keys-api-openapi.yml
  format: yaml
  label: Signvoy API Keys API
  slug: signvoy-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-api-keys-api-openapi.yml
- filename: signvoy-com-billing-api-openapi.yml
  format: yaml
  label: Signvoy Billing API
  slug: signvoy-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-billing-api-openapi.yml
- filename: signvoy-com-contacts-api-openapi.yml
  format: yaml
  label: Signvoy Contacts API
  slug: signvoy-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-contacts-api-openapi.yml
- filename: signvoy-com-documents-api-openapi.yml
  format: yaml
  label: Signvoy Documents API
  slug: signvoy-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-documents-api-openapi.yml
- filename: signvoy-com-embed-api-openapi.yml
  format: yaml
  label: Signvoy Embed API
  slug: signvoy-com-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-embed-api-openapi.yml
- filename: signvoy-com-health-api-openapi.yml
  format: yaml
  label: Signvoy Health API
  slug: signvoy-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-health-api-openapi.yml
- filename: signvoy-com-mcp-api-openapi.yml
  format: yaml
  label: Signvoy MCP API
  slug: signvoy-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-mcp-api-openapi.yml
- filename: signvoy-com-notifications-api-openapi.yml
  format: yaml
  label: Signvoy Notifications API
  slug: signvoy-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-notifications-api-openapi.yml
- filename: signvoy-com-signatures-api-openapi.yml
  format: yaml
  label: Signvoy Signatures API
  slug: signvoy-com-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-signatures-api-openapi.yml
- filename: signvoy-com-signing-api-openapi.yml
  format: yaml
  label: Signvoy Signing API
  slug: signvoy-com-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-signing-api-openapi.yml
- filename: signvoy-com-submissions-api-openapi.yml
  format: yaml
  label: Signvoy Submissions API
  slug: signvoy-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-submissions-api-openapi.yml
- filename: signvoy-com-template-gallery-api-openapi.yml
  format: yaml
  label: Signvoy Template Gallery API
  slug: signvoy-com-template-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-template-gallery-api-openapi.yml
- filename: signvoy-com-template-versions-api-openapi.yml
  format: yaml
  label: Signvoy Template Versions API
  slug: signvoy-com-template-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-template-versions-api-openapi.yml
- filename: signvoy-com-templates-api-openapi.yml
  format: yaml
  label: Signvoy Templates API
  slug: signvoy-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-templates-api-openapi.yml
- filename: signvoy-com-users-api-openapi.yml
  format: yaml
  label: Signvoy Users API
  slug: signvoy-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-users-api-openapi.yml
- filename: signvoy-com-webhooks-api-openapi.yml
  format: yaml
  label: Signvoy Webhooks API
  slug: signvoy-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-webhooks-api-openapi.yml
- filename: signvoy-com-workspaces-api-openapi.yml
  format: yaml
  label: Signvoy Workspaces API
  slug: signvoy-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-workspaces-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: signvoy.com
  spf: true
hosts:
- cert_expires: Dec 31 05:50:48 2026 GMT
  host: signvoy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Signvoy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signvoy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Signvoy
provider_slug: signvoy-com
slug: signvoy-com-domain-security
source_filename: signvoy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signvoy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 05:50:48 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: signvoy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signvoy-com/security/signvoy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- Document Automation
- Software-as-a-Service
- Productivity
---
