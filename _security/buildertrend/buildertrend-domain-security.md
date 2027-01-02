---
api_specs:
- filename: buildertrend-authentication-api-openapi.yml
  format: yaml
  label: Buildertrend Authentication API
  slug: buildertrend-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildertrend/openapi/buildertrend-authentication-api-openapi.yml
- filename: buildertrend-jobs-api-openapi.yml
  format: yaml
  label: Buildertrend Jobs API
  slug: buildertrend-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildertrend/openapi/buildertrend-jobs-api-openapi.yml
- filename: buildertrend-tasks-api-openapi.yml
  format: yaml
  label: Buildertrend Tasks API
  slug: buildertrend-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildertrend/openapi/buildertrend-tasks-api-openapi.yml
- filename: buildertrend-utility-api-openapi.yml
  format: yaml
  label: Buildertrend Utility API
  slug: buildertrend-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildertrend/openapi/buildertrend-utility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:domain@buildertrend.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: buildertrend.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - twilio
hosts:
- cert_expires: Feb 14 08:01:00 2027 GMT
  host: buildertrend.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 08:13:52 2027 GMT
  host: developer.buildertrend.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Buildertrend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Buildertrend, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Buildertrend
provider_slug: buildertrend
slug: buildertrend-domain-security
source_filename: buildertrend-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buildertrend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:01:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.buildertrend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 08:13:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: buildertrend.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:domain@buildertrend.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buildertrend/security/buildertrend-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Construction
- Construction Management
- Residential Construction
- Home Builders
- Remodeling
- Specialty Contractors
- Project Management
- Job Costing
- Estimating
- Scheduling
- CRM
- Proposals
- Change Orders
- Purchase Orders
- Invoicing
- Client Portal
- Subcontractor Portal
- Mobile App
- Software-as-a-Service
- Vertical SaaS
- Construction Technology
---
