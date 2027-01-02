---
api_specs:
- filename: disputes-online-categories-api-openapi.yml
  format: yaml
  label: Disputes.online Categories API
  slug: disputes-online-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disputes-online/openapi/disputes-online-categories-api-openapi.yml
- filename: disputes-online-disputes-api-openapi.yml
  format: yaml
  label: Disputes.online Disputes API
  slug: disputes-online-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disputes-online/openapi/disputes-online-disputes-api-openapi.yml
- filename: disputes-online-feeds-api-openapi.yml
  format: yaml
  label: Disputes.online Feeds API
  slug: disputes-online-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disputes-online/openapi/disputes-online-feeds-api-openapi.yml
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
  domain: disputes.online
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 07:55:53 2027 GMT
  host: disputes.online
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Disputes.online Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Disputes.online, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Disputes.online
provider_slug: disputes-online
slug: disputes-online-domain-security
source_filename: disputes-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: disputes.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 07:55:53 2027 GMT\n  hsts: false\ndomains:\n- domain: disputes.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/disputes-online/security/disputes-online-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Dispute
- Community
- Predictions
- Sports
- Politics
---
