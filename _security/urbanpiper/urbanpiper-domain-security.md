---
api_specs:
- filename: urbanpiper-aggregator-api-openapi.yml
  format: yaml
  label: UrbanPiper Aggregator API
  slug: urbanpiper-aggregator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanpiper/openapi/urbanpiper-aggregator-api-openapi.yml
- filename: urbanpiper-menu-api-openapi.yml
  format: yaml
  label: UrbanPiper Menu API
  slug: urbanpiper-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanpiper/openapi/urbanpiper-menu-api-openapi.yml
- filename: urbanpiper-orders-api-openapi.yml
  format: yaml
  label: UrbanPiper Orders API
  slug: urbanpiper-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanpiper/openapi/urbanpiper-orders-api-openapi.yml
- filename: urbanpiper-stores-api-openapi.yml
  format: yaml
  label: UrbanPiper Stores API
  slug: urbanpiper-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanpiper/openapi/urbanpiper-stores-api-openapi.yml
- filename: urbanpiper-webhooks-api-openapi.yml
  format: yaml
  label: UrbanPiper Webhooks API
  slug: urbanpiper-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanpiper/openapi/urbanpiper-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: urbanpiper.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jan 29 04:48:32 2027 GMT
  host: www.urbanpiper.com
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
- cert_expires: Feb  1 15:34:32 2027 GMT
  host: api-docs.urbanpiper.com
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
- cert_expires: Feb  1 07:05:25 2027 GMT
  host: pos-int.urbanpiper.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UrbanPiper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UrbanPiper, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: UrbanPiper
provider_slug: urbanpiper
slug: urbanpiper-domain-security
source_filename: urbanpiper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.urbanpiper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 04:48:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.urbanpiper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 15:34:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pos-int.urbanpiper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:05:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: urbanpiper.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urbanpiper/security/urbanpiper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Food Delivery
- Ordering
- Point-of-Sale
- Aggregators
- Commerce
---
