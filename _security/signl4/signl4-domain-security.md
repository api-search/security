---
api_specs:
- filename: signl4-events-api-openapi.yml
  format: yaml
  label: SIGNL4 Events API
  slug: signl4-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signl4/openapi/signl4-events-api-openapi.yml
- filename: signl4-webhook-api-openapi.yml
  format: yaml
  label: SIGNL4 Webhook API
  slug: signl4-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signl4/openapi/signl4-webhook-api-openapi.yml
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
  domain: signl4.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 09:17:22 2027 GMT
  host: www.signl4.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 03:07:18 2027 GMT
  host: docs.signl4.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: connect.signl4.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SIGNL4 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SIGNL4, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SIGNL4
provider_slug: signl4
slug: signl4-domain-security
source_filename: signl4-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.signl4.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:17:22 2027 GMT\n  hsts: false\n- host: docs.signl4.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:07:18 2027 GMT\n  hsts: false\n- host: connect.signl4.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: signl4.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signl4/security/signl4-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Alerting
- Incident Management
- On-Call
- Mobile Alerts
- Notification
- DevOps
- IT Operations
- Monitoring
---
