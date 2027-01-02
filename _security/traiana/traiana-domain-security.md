---
api_specs:
- filename: traiana-allocations-api-openapi.yml
  format: yaml
  label: Traiana Allocations API
  slug: traiana-allocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traiana/openapi/traiana-allocations-api-openapi.yml
- filename: traiana-compression-api-openapi.yml
  format: yaml
  label: Traiana Compression API
  slug: traiana-compression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traiana/openapi/traiana-compression-api-openapi.yml
- filename: traiana-credit-limits-api-openapi.yml
  format: yaml
  label: Traiana Credit Limits API
  slug: traiana-credit-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traiana/openapi/traiana-credit-limits-api-openapi.yml
- filename: traiana-designation-notices-api-openapi.yml
  format: yaml
  label: Traiana Designation Notices API
  slug: traiana-designation-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traiana/openapi/traiana-designation-notices-api-openapi.yml
- filename: traiana-give-ups-api-openapi.yml
  format: yaml
  label: Traiana Give-Ups API
  slug: traiana-give-ups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traiana/openapi/traiana-give-ups-api-openapi.yml
- filename: traiana-matching-api-openapi.yml
  format: yaml
  label: Traiana Matching API
  slug: traiana-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traiana/openapi/traiana-matching-api-openapi.yml
- filename: traiana-netting-api-openapi.yml
  format: yaml
  label: Traiana Netting API
  slug: traiana-netting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traiana/openapi/traiana-netting-api-openapi.yml
- filename: traiana-settlement-api-openapi.yml
  format: yaml
  label: Traiana Settlement API
  slug: traiana-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traiana/openapi/traiana-settlement-api-openapi.yml
- filename: traiana-trades-api-openapi.yml
  format: yaml
  label: Traiana Trades API
  slug: traiana-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traiana/openapi/traiana-trades-api-openapi.yml
- filename: traiana-utilization-api-openapi.yml
  format: yaml
  label: Traiana Utilization API
  slug: traiana-utilization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traiana/openapi/traiana-utilization-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: osttra.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cmegroup.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - postman
  - slack
  - stripe
  - twilio
  - webex
hosts:
- cert_expires: Feb  7 21:54:21 2027 GMT
  host: www.osttra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: www.cmegroup.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.traiana.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Traiana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Traiana, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Traiana
provider_slug: traiana
slug: traiana-domain-security
source_filename: traiana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.osttra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 21:54:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.cmegroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: null\n- host: api.traiana.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: osttra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cmegroup.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - postman\n  - slack\n  - stripe\n  - twilio\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traiana/security/traiana-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fintech
- Foreign Exchange
- Post-Trade Processing
- Risk Management
---
