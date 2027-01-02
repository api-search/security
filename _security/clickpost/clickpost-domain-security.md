---
api_specs:
- filename: clickpost-cancellation-api-openapi.yml
  format: yaml
  label: ClickPost Cancellation API
  slug: clickpost-cancellation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickpost/openapi/clickpost-cancellation-api-openapi.yml
- filename: clickpost-label-api-openapi.yml
  format: yaml
  label: ClickPost Label API
  slug: clickpost-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickpost/openapi/clickpost-label-api-openapi.yml
- filename: clickpost-order-api-openapi.yml
  format: yaml
  label: ClickPost Order API
  slug: clickpost-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickpost/openapi/clickpost-order-api-openapi.yml
- filename: clickpost-pickup-api-openapi.yml
  format: yaml
  label: ClickPost Pickup API
  slug: clickpost-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickpost/openapi/clickpost-pickup-api-openapi.yml
- filename: clickpost-recommendation-api-openapi.yml
  format: yaml
  label: ClickPost Recommendation API
  slug: clickpost-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickpost/openapi/clickpost-recommendation-api-openapi.yml
- filename: clickpost-serviceability-api-openapi.yml
  format: yaml
  label: ClickPost Serviceability API
  slug: clickpost-serviceability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickpost/openapi/clickpost-serviceability-api-openapi.yml
- filename: clickpost-tracking-api-openapi.yml
  format: yaml
  label: ClickPost Tracking API
  slug: clickpost-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickpost/openapi/clickpost-tracking-api-openapi.yml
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
  domain: clickpost.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: clickpost.in
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
  - slack
hosts:
- cert_expires: Feb 17 14:06:53 2027 GMT
  host: www.clickpost.ai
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
- cert_expires: Feb 12 19:13:04 2027 GMT
  host: docs.clickpost.ai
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
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: www.clickpost.in
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ClickPost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClickPost, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ClickPost
provider_slug: clickpost
slug: clickpost-domain-security
source_filename: clickpost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clickpost.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:06:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.clickpost.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 19:13:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.clickpost.in\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: clickpost.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - amazon-ses\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: clickpost.in\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - google\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clickpost/security/clickpost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Carrier
- Delivery
- E-commerce Logistics
- Logistics
- Returns
- Shipping
- Supply Chain
- Tracking
---
