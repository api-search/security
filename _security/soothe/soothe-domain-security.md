---
api_specs:
- filename: soothe-health-api-openapi.yml
  format: yaml
  label: Soothe Health API
  slug: soothe-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soothe/openapi/soothe-health-api-openapi.yml
- filename: soothe-manifest-json-api-openapi.yml
  format: yaml
  label: Soothe Manifest.json API
  slug: soothe-manifest-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soothe/openapi/soothe-manifest-json-api-openapi.yml
- filename: soothe-soothe-help-center-mirror-api-openapi.yml
  format: yaml
  label: Soothe Soothe Help Center Mirror API
  slug: soothe-soothe-help-center-mirror-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soothe/openapi/soothe-soothe-help-center-mirror-api-openapi.yml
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
  domain: soothe.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - postman
  - stripe
  - twilio
hosts:
- cert_expires: May  9 23:59:59 2027 GMT
  host: www.soothe.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 09:57:44 2027 GMT
  host: help.soothe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Soothe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Soothe, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Soothe
provider_slug: soothe
slug: soothe-domain-security
source_filename: soothe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.soothe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: false\n- host: help.soothe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:57:44 2027 GMT\n  hsts: null\ndomains:\n- domain: soothe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - postman\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soothe/security/soothe-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Wellness
- Health and Wellness
- Massage
- Marketplace
- On-Demand Services
- Beauty
- Corporate Wellness
- Hospitality
- Consumer Services
- Local Services
- Booking
---
