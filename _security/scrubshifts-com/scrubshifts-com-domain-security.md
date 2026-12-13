---
api_specs:
- filename: scrubshifts-com-jobs-api-openapi.yml
  format: yaml
  label: ScrubShifts Jobs API
  slug: scrubshifts-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrubshifts-com/openapi/scrubshifts-com-jobs-api-openapi.yml
- filename: scrubshifts-com-pay-api-openapi.yml
  format: yaml
  label: ScrubShifts Pay API
  slug: scrubshifts-com-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrubshifts-com/openapi/scrubshifts-com-pay-api-openapi.yml
- filename: scrubshifts-com-subscriptions-api-openapi.yml
  format: yaml
  label: ScrubShifts Subscriptions API
  slug: scrubshifts-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrubshifts-com/openapi/scrubshifts-com-subscriptions-api-openapi.yml
- filename: scrubshifts-com-taxonomy-api-openapi.yml
  format: yaml
  label: ScrubShifts Taxonomy API
  slug: scrubshifts-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrubshifts-com/openapi/scrubshifts-com-taxonomy-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scrubshifts.com
  spf: true
hosts:
- cert_expires: Feb 20 21:12:54 2027 GMT
  host: scrubshifts.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ScrubShifts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScrubShifts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ScrubShifts
provider_slug: scrubshifts-com
slug: scrubshifts-com-domain-security
source_filename: scrubshifts-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrubshifts.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 21:12:54 2027 GMT\n  hsts: false\ndomains:\n- domain: scrubshifts.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrubshifts-com/security/scrubshifts-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Healthcare
- Job
- Aggregator
- Nursing
---
