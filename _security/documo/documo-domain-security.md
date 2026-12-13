---
api_specs:
- filename: documo-account-api-openapi.yml
  format: yaml
  label: Documo Account API
  slug: documo-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/documo/openapi/documo-account-api-openapi.yml
- filename: documo-fax-api-openapi.yml
  format: yaml
  label: Documo Fax API
  slug: documo-fax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/documo/openapi/documo-fax-api-openapi.yml
- filename: documo-numbers-api-openapi.yml
  format: yaml
  label: Documo Numbers API
  slug: documo-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/documo/openapi/documo-numbers-api-openapi.yml
- filename: documo-webhooks-api-openapi.yml
  format: yaml
  label: Documo Webhooks API
  slug: documo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/documo/openapi/documo-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: documo.com
  spf: true
hosts:
- cert_expires: Mar  1 10:55:17 2027 GMT
  host: www.documo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 15 00:16:01 2027 GMT
  host: docs.documo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 21 11:30:11 2027 GMT
  host: api.documo.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Documo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Documo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Documo
provider_slug: documo
slug: documo-domain-security
source_filename: documo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.documo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:55:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.documo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:16:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.documo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 11:30:11 2027 GMT\n  hsts: null\ndomains:\n- domain: documo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/documo/security/documo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fax
- Cloud Fax
- Document Delivery
- HIPAA
- Communications
---
