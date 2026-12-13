---
api_specs:
- filename: turbometrics-io-account-api-openapi.yml
  format: yaml
  label: Turbometrics Account API
  slug: turbometrics-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-account-api-openapi.yml
- filename: turbometrics-io-alerts-api-openapi.yml
  format: yaml
  label: Turbometrics Alerts API
  slug: turbometrics-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-alerts-api-openapi.yml
- filename: turbometrics-io-changes-api-openapi.yml
  format: yaml
  label: Turbometrics Changes API
  slug: turbometrics-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-changes-api-openapi.yml
- filename: turbometrics-io-domains-api-openapi.yml
  format: yaml
  label: Turbometrics Domains API
  slug: turbometrics-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-domains-api-openapi.yml
- filename: turbometrics-io-live-data-rum-api-openapi.yml
  format: yaml
  label: Turbometrics Live data (RUM) API
  slug: turbometrics-io-live-data-rum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-live-data-rum-api-openapi.yml
- filename: turbometrics-io-scans-api-openapi.yml
  format: yaml
  label: Turbometrics Scans API
  slug: turbometrics-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-scans-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: turbometrics.io
  spf: true
hosts:
- cert_expires: Dec 28 18:33:37 2026 GMT
  host: turbometrics.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Turbometrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turbometrics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Turbometrics
provider_slug: turbometrics-io
slug: turbometrics-io-domain-security
source_filename: turbometrics-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turbometrics.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 18:33:37 2026 GMT\n  hsts: false\ndomains:\n- domain: turbometrics.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turbometrics-io/security/turbometrics-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Performance
- Monitoring
- GDPR
- Analytics
---
