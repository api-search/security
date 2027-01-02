---
api_specs:
- filename: 17track-tracking-api-openapi.yml
  format: yaml
  label: 17TRACK Tracking API
  slug: 17track-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/17track/openapi/17track-tracking-api-openapi.yml
- filename: 17track-webhooks-api-openapi.yml
  format: yaml
  label: 17TRACK Webhooks API
  slug: 17track-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/17track/openapi/17track-webhooks-api-openapi.yml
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
  domain: 17track.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - google
hosts:
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: www.17track.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: api.17track.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 17TRACK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 17TRACK, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 17TRACK
provider_slug: 17track
slug: 17track-domain-security
source_filename: 17track-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.17track.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: false\n- host: api.17track.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: 17track.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/17track/security/17track-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Shipping
- Package Tracking
- Logistics
- Carrier
- Delivery
- Webhook
---
