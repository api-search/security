---
api_specs:
- filename: guardant-health-orders-api-openapi.yml
  format: yaml
  label: Guardant Health Orders API
  slug: guardant-health-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardant-health/openapi/guardant-health-orders-api-openapi.yml
- filename: guardant-health-results-api-openapi.yml
  format: yaml
  label: Guardant Health Results API
  slug: guardant-health-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardant-health/openapi/guardant-health-results-api-openapi.yml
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
  domain: guardanthealth.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - openai
  - slack
  - twilio
hosts:
- cert_expires: Jun  5 01:00:27 2027 GMT
  host: www.guardanthealth.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 01:00:27 2027 GMT
  host: guardanthealth.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  4 23:59:59 2027 GMT
  host: portal.guardanthealth.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Guardant Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Guardant Health, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Guardant Health
provider_slug: guardant-health
slug: guardant-health-domain-security
source_filename: guardant-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.guardanthealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 01:00:27 2027 GMT\n  hsts: false\n- host: guardanthealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 01:00:27 2027 GMT\n  hsts: false\n- host: portal.guardanthealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: guardanthealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - openai\n  - slack\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guardant-health/security/guardant-health-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Healthcare
- Precision Oncology
- Liquid Biopsy
- Genomics
- EMR Integration
- Diagnostics
---
