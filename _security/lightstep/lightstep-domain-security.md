---
api_specs:
- filename: openapi
  format: yaml
  label: Lightstep API
  slug: lightstep-api
  spec_type: OpenAPI
  url: https://docs.lightstep.com/openapi
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lightstep.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: lightstep.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 13:46:18 2027 GMT
  host: docs.lightstep.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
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
name: Lightstep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightstep, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Lightstep
provider_slug: lightstep
slug: lightstep-domain-security
source_filename: lightstep-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lightstep.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\n- host: docs.lightstep.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 13:46:18 2027 GMT\n  hsts: false\ndomains:\n- domain: lightstep.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightstep/security/lightstep-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- APM
- Distributed Tracing
- Microservices
- Monitoring
- Observability
- OpenTelemetry
---
