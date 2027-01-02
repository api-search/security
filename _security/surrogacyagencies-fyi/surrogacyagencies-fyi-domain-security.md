---
api_specs:
- filename: surrogacyagencies-fyi-listings-api-openapi.yml
  format: yaml
  label: Surrogacy Agencies Listings API
  slug: surrogacyagencies-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surrogacyagencies-fyi/openapi/surrogacyagencies-fyi-listings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: surrogacyagencies.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 30 23:05:29 2027 GMT
  host: surrogacyagencies.fyi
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
name: Surrogacy Agencies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Surrogacy Agencies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Surrogacy Agencies
provider_slug: surrogacyagencies-fyi
slug: surrogacyagencies-fyi-domain-security
source_filename: surrogacyagencies-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: surrogacyagencies.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:05:29 2027 GMT\n  hsts: false\ndomains:\n- domain: surrogacyagencies.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/surrogacyagencies-fyi/security/surrogacyagencies-fyi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
