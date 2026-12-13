---
api_specs:
- filename: scribe-mail-com-analytics-api-openapi.yml
  format: yaml
  label: Scribe Mail Analytics API
  slug: scribe-mail-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-analytics-api-openapi.yml
- filename: scribe-mail-com-anchors-api-openapi.yml
  format: yaml
  label: Scribe Mail Anchors API
  slug: scribe-mail-com-anchors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-anchors-api-openapi.yml
- filename: scribe-mail-com-billing-api-openapi.yml
  format: yaml
  label: Scribe Mail Billing API
  slug: scribe-mail-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-billing-api-openapi.yml
- filename: scribe-mail-com-campaigns-api-openapi.yml
  format: yaml
  label: Scribe Mail Campaigns API
  slug: scribe-mail-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-campaigns-api-openapi.yml
- filename: scribe-mail-com-integration-entities-api-openapi.yml
  format: yaml
  label: Scribe Mail Integration Entities API
  slug: scribe-mail-com-integration-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-integration-entities-api-openapi.yml
- filename: scribe-mail-com-signature-templates-api-openapi.yml
  format: yaml
  label: Scribe Mail Signature Templates API
  slug: scribe-mail-com-signature-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-signature-templates-api-openapi.yml
- filename: scribe-mail-com-smart-fields-api-openapi.yml
  format: yaml
  label: Scribe Mail Smart Fields API
  slug: scribe-mail-com-smart-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-smart-fields-api-openapi.yml
- filename: scribe-mail-com-teammates-api-openapi.yml
  format: yaml
  label: Scribe Mail Teammates API
  slug: scribe-mail-com-teammates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-teammates-api-openapi.yml
- filename: scribe-mail-com-workspace-api-openapi.yml
  format: yaml
  label: Scribe Mail Workspace API
  slug: scribe-mail-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-workspace-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-23'
    index:
    - alpn:
      - h2
      target: www.scribe-mail.com
    published: true
  dnssec: true
  domain: scribe-mail.com
  spf: true
hosts:
- cert_expires: Feb 11 13:31:31 2027 GMT
  host: scribe-mail.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scribe Mail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scribe Mail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Scribe Mail
provider_slug: scribe-mail-com
slug: scribe-mail-com-domain-security
source_filename: scribe-mail-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scribe-mail.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:31:31 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: scribe-mail.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: true\n    index:\n    - target: www.scribe-mail.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/scribe-mail-com/security/scribe-mail-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Email Signature
- Software-as-a-Service
- Enterprise
- Artificial Intelligence
---
