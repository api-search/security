---
api_specs:
- filename: leeo-insurance-services-aggregates-api-openapi.yml
  format: yaml
  label: LEEO Insurance Services Aggregates API
  slug: leeo-insurance-services-aggregates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leeo-insurance-services/openapi/leeo-insurance-services-aggregates-api-openapi.yml
- filename: leeo-insurance-services-drivers-api-openapi.yml
  format: yaml
  label: LEEO Insurance Services Drivers API
  slug: leeo-insurance-services-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leeo-insurance-services/openapi/leeo-insurance-services-drivers-api-openapi.yml
- filename: leeo-insurance-services-reports-api-openapi.yml
  format: yaml
  label: LEEO Insurance Services Reports API
  slug: leeo-insurance-services-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leeo-insurance-services/openapi/leeo-insurance-services-reports-api-openapi.yml
- filename: leeo-insurance-services-trips-api-openapi.yml
  format: yaml
  label: LEEO Insurance Services Trips API
  slug: leeo-insurance-services-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leeo-insurance-services/openapi/leeo-insurance-services-trips-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: leeoinsurance.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - slack
hosts:
- cert_expires: Jan 20 01:47:23 2027 GMT
  host: leeoinsurance.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 30 18:00:53 2027 GMT
  host: docs.leeoinsurance.com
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
- cert_expires: May 27 01:05:59 2027 GMT
  host: api.leeoinsurance.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LEEO Insurance Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LEEO Insurance Services, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LEEO Insurance Services
provider_slug: leeo-insurance-services
slug: leeo-insurance-services-domain-security
source_filename: leeo-insurance-services-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leeoinsurance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 01:47:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.leeoinsurance.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 18:00:53 2027 GMT\n  hsts: false\n- host: api.leeoinsurance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 01:05:59 2027 GMT\n  hsts: null\ndomains:\n- domain: leeoinsurance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leeo-insurance-services/security/leeo-insurance-services-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance
- Insurtech
- Commercial Auto Insurance
- Telematics
- Fleet Management
- Driving Behavior
- Risk Management
- Managing General Agent
- Mobile SDK
---
