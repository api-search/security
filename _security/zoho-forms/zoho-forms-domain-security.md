---
api_specs:
- filename: zoho-forms-forms-api-openapi.yml
  format: yaml
  label: Zoho Forms Forms API
  slug: zoho-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-forms-api-openapi.yml
- filename: zoho-forms-records-api-openapi.yml
  format: yaml
  label: Zoho Forms Records API
  slug: zoho-forms-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-records-api-openapi.yml
- filename: zoho-forms-reports-api-openapi.yml
  format: yaml
  label: Zoho Forms Reports API
  slug: zoho-forms-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-reports-api-openapi.yml
- filename: zoho-forms-files-api-openapi.yml
  format: yaml
  label: Zoho Forms Files API
  slug: zoho-forms-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-files-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: zoho.com
  spf: true
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.zoho.com
  hsts: true
  hsts_max_age: 64072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: forms.zoho.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zoho Forms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoho Forms, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zoho Forms
provider_slug: zoho-forms
slug: zoho-forms-domain-security
source_filename: zoho-forms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoho.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: forms.zoho.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zoho.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoho-forms/security/zoho-forms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Forms
- Form Builder
- Surveys
- Data Collection
- Workflow Automation
- No-Code
- Zoho
---
