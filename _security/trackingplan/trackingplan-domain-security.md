---
api_specs:
- filename: trackingplan-export-api-openapi.yml
  format: yaml
  label: Trackingplan Export API
  slug: trackingplan-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingplan/openapi/trackingplan-export-api-openapi.yml
- filename: trackingplan-status-by-day-and-provider-api-openapi.yml
  format: yaml
  label: Trackingplan Status By Day And Provider API
  slug: trackingplan-status-by-day-and-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingplan/openapi/trackingplan-status-by-day-and-provider-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trackingplan.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 04:25:55 2027 GMT
  host: www.trackingplan.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trackingplan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trackingplan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trackingplan
provider_slug: trackingplan
slug: trackingplan-domain-security
source_filename: trackingplan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trackingplan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:25:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trackingplan.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trackingplan/security/trackingplan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Analytics
- Data Quality
- Tracking
- Monitoring
- Marketing
- Privacy
- Consent Management
---
