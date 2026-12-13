---
api_specs:
- filename: signathing-com-account-api-openapi.yml
  format: yaml
  label: Signathing Account API
  slug: signathing-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signathing-com/openapi/signathing-com-account-api-openapi.yml
- filename: signathing-com-documents-api-openapi.yml
  format: yaml
  label: Signathing Documents API
  slug: signathing-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signathing-com/openapi/signathing-com-documents-api-openapi.yml
- filename: signathing-com-templates-api-openapi.yml
  format: yaml
  label: Signathing Templates API
  slug: signathing-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signathing-com/openapi/signathing-com-templates-api-openapi.yml
- filename: signathing-com-usage-api-openapi.yml
  format: yaml
  label: Signathing Usage API
  slug: signathing-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signathing-com/openapi/signathing-com-usage-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: signathing.com
  spf: true
hosts:
- cert_expires: Jan 11 23:54:17 2027 GMT
  host: signathing.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Signathing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signathing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Signathing
provider_slug: signathing-com
slug: signathing-com-domain-security
source_filename: signathing-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signathing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 23:54:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: signathing.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signathing-com/security/signathing-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Signature
- Free
- Document Management
- Webhook
- MCP
---
