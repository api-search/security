---
api_specs:
- filename: outseta-activity-api-openapi.yml
  format: yaml
  label: Outseta Activity API
  slug: outseta-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-activity-api-openapi.yml
- filename: outseta-attribute-api-openapi.yml
  format: yaml
  label: Outseta Attribute API
  slug: outseta-attribute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-attribute-api-openapi.yml
- filename: outseta-billing-v2-api-openapi.yml
  format: yaml
  label: Outseta Billing (v2) API
  slug: outseta-billing-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-billing-v2-api-openapi.yml
- filename: outseta-billing-v3-api-openapi.yml
  format: yaml
  label: Outseta Billing (v3) API
  slug: outseta-billing-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-billing-v3-api-openapi.yml
- filename: outseta-crm-api-openapi.yml
  format: yaml
  label: Outseta CRM API
  slug: outseta-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-crm-api-openapi.yml
- filename: outseta-email-api-openapi.yml
  format: yaml
  label: Outseta Email API
  slug: outseta-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-email-api-openapi.yml
- filename: outseta-public-api-openapi.yml
  format: yaml
  label: Outseta Public API
  slug: outseta-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-public-api-openapi.yml
- filename: outseta-support-api-openapi.yml
  format: yaml
  label: Outseta Support API
  slug: outseta-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-support-api-openapi.yml
- filename: outseta-template-api-openapi.yml
  format: yaml
  label: Outseta Template API
  slug: outseta-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-template-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: outseta.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 05:53:33 2027 GMT
  host: www.outseta.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Outseta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Outseta, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Outseta
provider_slug: outseta
slug: outseta-domain-security
source_filename: outseta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.outseta.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:53:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: outseta.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/outseta/security/outseta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Membership
- Software-as-a-Service
- Billing
- CRM
---
