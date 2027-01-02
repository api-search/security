---
api_specs:
- filename: opentelemetry-logs-api-openapi.yml
  format: yaml
  label: OpenTelemetry Logs API
  slug: opentelemetry-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentelemetry/openapi/opentelemetry-logs-api-openapi.yml
- filename: opentelemetry-metrics-api-openapi.yml
  format: yaml
  label: OpenTelemetry Metrics API
  slug: opentelemetry-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentelemetry/openapi/opentelemetry-metrics-api-openapi.yml
- filename: opentelemetry-traces-api-openapi.yml
  format: yaml
  label: OpenTelemetry Traces API
  slug: opentelemetry-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentelemetry/openapi/opentelemetry-traces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/54403714"
  - 0 issue "letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/2185112545"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opentelemetry.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 15:59:07 2027 GMT
  host: opentelemetry.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenTelemetry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenTelemetry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: OpenTelemetry
provider_slug: opentelemetry
slug: opentelemetry-domain-security
source_filename: opentelemetry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opentelemetry.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 15:59:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: opentelemetry.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/54403714\"\n  - 0 issue \"letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/2185112545\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opentelemetry/security/opentelemetry-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud-Native
- Logging
- Metrics
- Monitoring
- Observability
- Open Source
- Tracing
---
