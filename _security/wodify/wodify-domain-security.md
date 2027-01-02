---
api_specs:
- filename: wodify-classes-api-openapi.yml
  format: yaml
  label: Wodify Classes API
  slug: wodify-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wodify/openapi/wodify-classes-api-openapi.yml
- filename: wodify-clients-api-openapi.yml
  format: yaml
  label: Wodify Clients API
  slug: wodify-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wodify/openapi/wodify-clients-api-openapi.yml
- filename: wodify-communications-api-openapi.yml
  format: yaml
  label: Wodify Communications API
  slug: wodify-communications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wodify/openapi/wodify-communications-api-openapi.yml
- filename: wodify-financials-api-openapi.yml
  format: yaml
  label: Wodify Financials API
  slug: wodify-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wodify/openapi/wodify-financials-api-openapi.yml
- filename: wodify-leads-api-openapi.yml
  format: yaml
  label: Wodify Leads API
  slug: wodify-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wodify/openapi/wodify-leads-api-openapi.yml
- filename: wodify-memberships-api-openapi.yml
  format: yaml
  label: Wodify Memberships API
  slug: wodify-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wodify/openapi/wodify-memberships-api-openapi.yml
- filename: wodify-programs-api-openapi.yml
  format: yaml
  label: Wodify Programs API
  slug: wodify-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wodify/openapi/wodify-programs-api-openapi.yml
- filename: wodify-reference-api-openapi.yml
  format: yaml
  label: Wodify Reference API
  slug: wodify-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wodify/openapi/wodify-reference-api-openapi.yml
- filename: wodify-services-api-openapi.yml
  format: yaml
  label: Wodify Services API
  slug: wodify-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wodify/openapi/wodify-services-api-openapi.yml
- filename: wodify-workouts-api-openapi.yml
  format: yaml
  label: Wodify Workouts API
  slug: wodify-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wodify/openapi/wodify-workouts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wodify.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
hosts:
- cert_expires: Mar  9 03:14:44 2027 GMT
  host: www.wodify.com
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
- cert_expires: Feb  8 11:09:52 2027 GMT
  host: docs.wodify.com
  hsts: null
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
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: api.wodify.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wodify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wodify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wodify
provider_slug: wodify
slug: wodify-domain-security
source_filename: wodify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wodify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 03:14:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.wodify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:09:52 2027 GMT\n  hsts: null\n- host: api.wodify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: wodify.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\
  \n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wodify/security/wodify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fitness
- Gym Management
- Membership Management
- Fitness Software
- CrossFit
- Class Scheduling
- Billing
- Wellness
- Software-as-a-Service
---
