---
api_specs:
- filename: zoho-sign-accounts-api-openapi.yml
  format: yaml
  label: Zoho Sign Accounts API
  slug: zoho-sign-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-sign/openapi/zoho-sign-accounts-api-openapi.yml
- filename: zoho-sign-requests-api-openapi.yml
  format: yaml
  label: Zoho Sign Requests API
  slug: zoho-sign-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-sign/openapi/zoho-sign-requests-api-openapi.yml
- filename: zoho-sign-templates-api-openapi.yml
  format: yaml
  label: Zoho Sign Templates API
  slug: zoho-sign-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-sign/openapi/zoho-sign-templates-api-openapi.yml
- filename: zoho-sign-users-api-openapi.yml
  format: yaml
  label: Zoho Sign Users API
  slug: zoho-sign-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-sign/openapi/zoho-sign-users-api-openapi.yml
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
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: sign.zoho.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zoho Sign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoho Sign, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zoho Sign
provider_slug: zoho-sign
slug: zoho-sign-domain-security
source_filename: zoho-sign-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoho.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: sign.zoho.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zoho.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoho-sign/security/zoho-sign-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- Document Management
- Digital Signature
- Signature Workflows
- Templates
- Compliance
---
