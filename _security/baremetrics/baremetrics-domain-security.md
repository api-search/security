---
api_specs:
- filename: baremetrics-annotations-api-openapi.yml
  format: yaml
  label: Baremetrics Annotations API
  slug: baremetrics-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baremetrics/openapi/baremetrics-annotations-api-openapi.yml
- filename: baremetrics-charges-api-openapi.yml
  format: yaml
  label: Baremetrics Charges API
  slug: baremetrics-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baremetrics/openapi/baremetrics-charges-api-openapi.yml
- filename: baremetrics-customers-api-openapi.yml
  format: yaml
  label: Baremetrics Customers API
  slug: baremetrics-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baremetrics/openapi/baremetrics-customers-api-openapi.yml
- filename: baremetrics-events-api-openapi.yml
  format: yaml
  label: Baremetrics Events API
  slug: baremetrics-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baremetrics/openapi/baremetrics-events-api-openapi.yml
- filename: baremetrics-metrics-api-openapi.yml
  format: yaml
  label: Baremetrics Metrics API
  slug: baremetrics-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baremetrics/openapi/baremetrics-metrics-api-openapi.yml
- filename: baremetrics-plans-api-openapi.yml
  format: yaml
  label: Baremetrics Plans API
  slug: baremetrics-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baremetrics/openapi/baremetrics-plans-api-openapi.yml
- filename: baremetrics-subscriptions-api-openapi.yml
  format: yaml
  label: Baremetrics Subscriptions API
  slug: baremetrics-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baremetrics/openapi/baremetrics-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: baremetrics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 22 02:18:23 2027 GMT
  host: baremetrics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 16:04:30 2027 GMT
  host: developers.baremetrics.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 16:32:57 2027 GMT
  host: api.baremetrics.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Baremetrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Baremetrics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Baremetrics
provider_slug: baremetrics
slug: baremetrics-domain-security
source_filename: baremetrics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: baremetrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 02:18:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.baremetrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 16:04:30 2027 GMT\n  hsts: false\n- host: api.baremetrics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 16:32:57 2027 GMT\n  hsts: null\ndomains:\n- domain: baremetrics.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/baremetrics/security/baremetrics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Subscription Analytics
- MRR
- ARR
- Churn Rate
- LTV
- Revenue
- Stripe
- Financial Metrics
- Software-as-a-Service
---
