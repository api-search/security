---
api_specs:
- filename: awtomic-bundles-api-openapi.yml
  format: yaml
  label: Awtomic Bundles API
  slug: awtomic-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-bundles-api-openapi.yml
- filename: awtomic-customers-api-openapi.yml
  format: yaml
  label: Awtomic Customers API
  slug: awtomic-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-customers-api-openapi.yml
- filename: awtomic-moments-api-openapi.yml
  format: yaml
  label: Awtomic Moments API
  slug: awtomic-moments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-moments-api-openapi.yml
- filename: awtomic-selling-plan-groups-api-openapi.yml
  format: yaml
  label: Awtomic Selling plan groups API
  slug: awtomic-selling-plan-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-selling-plan-groups-api-openapi.yml
- filename: awtomic-subscriptions-api-openapi.yml
  format: yaml
  label: Awtomic Subscriptions API
  slug: awtomic-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-subscriptions-api-openapi.yml
- filename: awtomic-webhooks-api-openapi.yml
  format: yaml
  label: Awtomic Webhooks API
  slug: awtomic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: awtomic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: www.awtomic.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 03:25:24 2027 GMT
  host: docs.awtomic.com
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
- cert_expires: Jun 25 10:03:24 2027 GMT
  host: api.awtomic.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Awtomic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Awtomic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Awtomic
provider_slug: awtomic
slug: awtomic-domain-security
source_filename: awtomic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.awtomic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: false\n- host: docs.awtomic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 03:25:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.awtomic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 10:03:24 2027 GMT\n  hsts: null\ndomains:\n- domain: awtomic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/awtomic/security/awtomic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Wine
- Subscription
- E-Commerce
- Shopify
---
