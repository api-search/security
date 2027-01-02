---
api_specs:
- filename: form-health-core-api-openapi.yml
  format: yaml
  label: Form Health Core API
  slug: form-health-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/form-health/openapi/form-health-core-api-openapi.yml
- filename: form-health-mcp-api-openapi.yml
  format: yaml
  label: Form Health MCP API
  slug: form-health-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/form-health/openapi/form-health-mcp-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@formhealth.co"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: formhealth.co
  spf: true
hosts:
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: www.formhealth.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Form Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Form Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Form Health
provider_slug: form-health
slug: form-health-domain-security
source_filename: form-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.formhealth.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: formhealth.co\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:security@formhealth.co\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/form-health/security/form-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Weight Loss
- Obesity Management
- Health Plans
- Clinical Care
---
