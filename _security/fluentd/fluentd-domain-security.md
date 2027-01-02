---
api_specs:
- filename: fluentd-forward-protocol-asyncapi.yml
  format: yaml
  label: Fluentd Forward Protocol
  slug: fluentd-forward-protocol
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/fluentd/asyncapi/fluentd-forward-protocol-asyncapi.yml
- filename: fluentd-events-api-openapi.yml
  format: yaml
  label: Fluentd Events API
  slug: fluentd-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluentd/openapi/fluentd-events-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fluentd.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 20:48:26 2027 GMT
  host: www.fluentd.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 20:48:26 2027 GMT
  host: docs.fluentd.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fluentd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fluentd, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fluentd
provider_slug: fluentd
slug: fluentd-domain-security
source_filename: fluentd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fluentd.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 20:48:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.fluentd.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 20:48:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fluentd.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fluentd/security/fluentd-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Data Collection
- Logging
- Open Source
---
