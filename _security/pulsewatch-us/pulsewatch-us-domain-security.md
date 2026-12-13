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
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: pulsewatch.us
  spf: true
hosts:
- cert_expires: Jan 10 07:22:19 2027 GMT
  host: pulsewatch.us
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PulseWatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PulseWatch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PulseWatch
provider_slug: pulsewatch-us
slug: pulsewatch-us-domain-security
source_filename: pulsewatch-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pulsewatch.us\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 07:22:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pulsewatch.us\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pulsewatch-us/security/pulsewatch-us-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Monitoring
- Outage
- Service Health
- Digital Infrastructure
- Real-Time
---
