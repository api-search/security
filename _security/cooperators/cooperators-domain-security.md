---
api_specs:
- filename: cooperators-event-insurance-api-openapi.yml
  format: yaml
  label: The Co-operators Event Insurance API
  slug: cooperators-event-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cooperators/openapi/cooperators-event-insurance-api-openapi.yml
- filename: cooperators-tenant-insurance-api-openapi.yml
  format: yaml
  label: The Co-operators Tenant Insurance API
  slug: cooperators-tenant-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cooperators/openapi/cooperators-tenant-insurance-api-openapi.yml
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
  domain: cooperators.ca
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - facebook
  - google
  - miro
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: duuo.ca
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: May 27 23:59:59 2027 GMT
  host: www.cooperators.ca
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 12:09:49 2027 GMT
  host: duuo.ca
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The Co-operators Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Co-operators, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Co-operators
provider_slug: cooperators
slug: cooperators-domain-security
source_filename: cooperators-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cooperators.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 23:59:59 2027 GMT\n  hsts: false\n- host: duuo.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 12:09:49 2027 GMT\n  hsts: false\ndomains:\n- domain: cooperators.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - miro\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: duuo.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cooperators/security/cooperators-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Insurance
- Canada
- Property and Casualty
- Life Insurance
- Group Benefits
- Embedded Insurance
- Cooperative
- Wealth Management
- Partner API
---
