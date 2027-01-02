---
api_specs:
- filename: pulsewatch-us-incidents-api-openapi.yml
  format: yaml
  label: PulseWatch Incidents API
  slug: pulsewatch-us-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsewatch-us/openapi/pulsewatch-us-incidents-api-openapi.yml
- filename: pulsewatch-us-status-api-openapi.yml
  format: yaml
  label: PulseWatch Status API
  slug: pulsewatch-us-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsewatch-us/openapi/pulsewatch-us-status-api-openapi.yml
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
  domain: pulsewatch.us
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 09:50:13 2027 GMT
  host: pulsewatch.us
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 06:58:58 2027 GMT
  host: api.pulsewatch.us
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PulseWatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PulseWatch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PulseWatch
provider_slug: pulsewatch-us
slug: pulsewatch-us-domain-security
source_filename: pulsewatch-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pulsewatch.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:50:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pulsewatch.us\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:58:58 2027 GMT\n  hsts: false\ndomains:\n- domain: pulsewatch.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pulsewatch-us/security/pulsewatch-us-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Monitoring
- Outage
- Service Health
- Digital Infrastructure
- Real-Time
---
