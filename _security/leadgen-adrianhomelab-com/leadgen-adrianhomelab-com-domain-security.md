---
api_specs:
- filename: leadgen-adrianhomelab-com-account-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Account API
  slug: leadgen-adrianhomelab-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-account-api-openapi.yml
- filename: leadgen-adrianhomelab-com-alerts-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Alerts API
  slug: leadgen-adrianhomelab-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-alerts-api-openapi.yml
- filename: leadgen-adrianhomelab-com-billing-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Billing API
  slug: leadgen-adrianhomelab-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-billing-api-openapi.yml
- filename: leadgen-adrianhomelab-com-feedback-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Feedback API
  slug: leadgen-adrianhomelab-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-feedback-api-openapi.yml
- filename: leadgen-adrianhomelab-com-free-key-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Free key API
  slug: leadgen-adrianhomelab-com-free-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-free-key-api-openapi.yml
- filename: leadgen-adrianhomelab-com-lookups-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Lookups API
  slug: leadgen-adrianhomelab-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-lookups-api-openapi.yml
- filename: leadgen-adrianhomelab-com-watchlist-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Watchlist API
  slug: leadgen-adrianhomelab-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-watchlist-api-openapi.yml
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
  domain: adrianhomelab.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 13:41:42 2027 GMT
  host: leadgen.adrianhomelab.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 13:41:42 2027 GMT
  host: leadgen-api.adrianhomelab.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Leadgen (Romanian company data) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leadgen (Romanian company data), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Leadgen (Romanian company data)
provider_slug: leadgen-adrianhomelab-com
slug: leadgen-adrianhomelab-com-domain-security
source_filename: leadgen-adrianhomelab-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leadgen.adrianhomelab.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 13:41:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: leadgen-api.adrianhomelab.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 13:41:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: adrianhomelab.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/leadgen-adrianhomelab-com/security/leadgen-adrianhomelab-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Romania
- Business
- ONRC
---
