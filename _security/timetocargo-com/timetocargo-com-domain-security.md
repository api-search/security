---
api_specs:
- filename: timetocargo-com-companies-api-openapi.yml
  format: yaml
  label: TimeToCargo Companies API
  slug: timetocargo-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-companies-api-openapi.yml
- filename: timetocargo-com-shipments-api-openapi.yml
  format: yaml
  label: TimeToCargo Shipments API
  slug: timetocargo-com-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-shipments-api-openapi.yml
- filename: timetocargo-com-tracking-api-openapi.yml
  format: yaml
  label: TimeToCargo Tracking API
  slug: timetocargo-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-tracking-api-openapi.yml
- filename: timetocargo-com-tracking-batch-api-openapi.yml
  format: yaml
  label: TimeToCargo Tracking Batch API
  slug: timetocargo-com-tracking-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-tracking-batch-api-openapi.yml
- filename: timetocargo-com-webhooks-api-openapi.yml
  format: yaml
  label: TimeToCargo Webhooks API
  slug: timetocargo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-webhooks-api-openapi.yml
- filename: timetocargo-com-api-key-api-openapi.yml
  format: yaml
  label: TimeToCargo API Key API
  slug: timetocargo-com-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-api-key-api-openapi.yml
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
  domain: timetocargo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: timetocargo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:08:47 2027 GMT
  host: tracking.timetocargo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TimeToCargo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TimeToCargo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TimeToCargo
provider_slug: timetocargo-com
slug: timetocargo-com-domain-security
source_filename: timetocargo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: timetocargo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: false\n- host: tracking.timetocargo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:08:47 2027 GMT\n  hsts: null\ndomains:\n- domain: timetocargo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/timetocargo-com/security/timetocargo-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Logistics
- Container Tracking
- Freight Visibility
---
