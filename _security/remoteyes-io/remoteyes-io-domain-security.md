---
api_specs:
- filename: remoteyes-io-companies-api-openapi.yml
  format: yaml
  label: remoteYes Companies API
  slug: remoteyes-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoteyes-io/openapi/remoteyes-io-companies-api-openapi.yml
- filename: remoteyes-io-filters-api-openapi.yml
  format: yaml
  label: remoteYes Filters API
  slug: remoteyes-io-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoteyes-io/openapi/remoteyes-io-filters-api-openapi.yml
- filename: remoteyes-io-jobs-api-openapi.yml
  format: yaml
  label: remoteYes Jobs API
  slug: remoteyes-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoteyes-io/openapi/remoteyes-io-jobs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: remoteyes.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 08:54:07 2027 GMT
  host: remoteyes.io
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
name: remoteYes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for remoteYes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: remoteYes
provider_slug: remoteyes-io
slug: remoteyes-io-domain-security
source_filename: remoteyes-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: remoteyes.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:54:07 2027 GMT\n  hsts: false\ndomains:\n- domain: remoteyes.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/remoteyes-io/security/remoteyes-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Remote Jobs
- AI
- Job Matching
- Career Platform
---
