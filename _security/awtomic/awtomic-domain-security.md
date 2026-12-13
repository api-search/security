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
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: awtomic.com
  spf: false
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: www.awtomic.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Awtomic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Awtomic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Awtomic
provider_slug: awtomic
slug: awtomic-domain-security
source_filename: awtomic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.awtomic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: awtomic.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/awtomic/security/awtomic-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Wine
- Subscription
- E-Commerce
- Shopify
---
