---
api_specs:
- filename: truebiz-async-web-presence-review-api-openapi.yml
  format: yaml
  label: TrueBiz Async Web Presence Review API
  slug: truebiz-async-web-presence-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-async-web-presence-review-api-openapi.yml
- filename: truebiz-fraud-searches-api-openapi.yml
  format: yaml
  label: TrueBiz Fraud Searches API
  slug: truebiz-fraud-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-fraud-searches-api-openapi.yml
- filename: truebiz-history-api-openapi.yml
  format: yaml
  label: TrueBiz History API
  slug: truebiz-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-history-api-openapi.yml
- filename: truebiz-industry-discovery-api-openapi.yml
  format: yaml
  label: TrueBiz Industry Discovery API
  slug: truebiz-industry-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-industry-discovery-api-openapi.yml
- filename: truebiz-industry-discovery-history-api-openapi.yml
  format: yaml
  label: TrueBiz Industry Discovery History API
  slug: truebiz-industry-discovery-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-industry-discovery-history-api-openapi.yml
- filename: truebiz-monitoring-alerts-api-openapi.yml
  format: yaml
  label: TrueBiz Monitoring Alerts API
  slug: truebiz-monitoring-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-monitoring-alerts-api-openapi.yml
- filename: truebiz-monitoring-domains-api-openapi.yml
  format: yaml
  label: TrueBiz Monitoring Domains API
  slug: truebiz-monitoring-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-monitoring-domains-api-openapi.yml
- filename: truebiz-web-presence-review-api-openapi.yml
  format: yaml
  label: TrueBiz Web Presence Review API
  slug: truebiz-web-presence-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-web-presence-review-api-openapi.yml
- filename: truebiz-web-presence-review-blocklist-api-openapi.yml
  format: yaml
  label: TrueBiz Web Presence Review Blocklist API
  slug: truebiz-web-presence-review-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-web-presence-review-blocklist-api-openapi.yml
- filename: truebiz-web-presence-review-history-api-openapi.yml
  format: yaml
  label: TrueBiz Web Presence Review History API
  slug: truebiz-web-presence-review-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-web-presence-review-history-api-openapi.yml
- filename: truebiz-website-status-api-openapi.yml
  format: yaml
  label: TrueBiz Website Status API
  slug: truebiz-website-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truebiz/openapi/truebiz-website-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: truebiz.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
  - postman
hosts:
- cert_expires: Jun 10 00:27:51 2027 GMT
  host: ae.truebiz.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:21:11 2027 GMT
  host: truebiz.io
  hsts: true
  hsts_max_age: 15552000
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
name: TrueBiz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrueBiz, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: TrueBiz
provider_slug: truebiz
slug: truebiz-domain-security
source_filename: truebiz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ae.truebiz.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 00:27:51 2027 GMT\n  hsts: null\n- host: truebiz.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:21:11 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: truebiz.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truebiz/security/truebiz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security
- Fraud Prevention
- Business Verification
- Merchant Risk
- KYB
- Underwriting
- Payments
- Monitoring
---
