---
api_specs:
- filename: uptime-kuma-openapi-generated.yml
  format: yaml
  label: Uptime Kuma API
  slug: uptime-kuma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptime-kuma/openapi/_ae-authored/uptime-kuma-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kuma.pet
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 17:53:22 2027 GMT
  host: uptime.kuma.pet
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
name: Uptime Kuma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uptime Kuma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Uptime Kuma
provider_slug: uptime-kuma
slug: uptime-kuma-domain-security
source_filename: uptime-kuma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uptime.kuma.pet\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:53:22 2027 GMT\n  hsts: false\ndomains:\n- domain: kuma.pet\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uptime-kuma/security/uptime-kuma-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Monitoring
- Self-Hosted
- Open Source
- Dashboards
- Alerts
---
