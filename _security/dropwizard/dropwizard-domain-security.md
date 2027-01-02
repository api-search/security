---
api_specs:
- filename: dropwizard-diagnostics-api-openapi.yml
  format: yaml
  label: Dropwizard Diagnostics API
  slug: dropwizard-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropwizard/openapi/dropwizard-diagnostics-api-openapi.yml
- filename: dropwizard-health-api-openapi.yml
  format: yaml
  label: Dropwizard Health API
  slug: dropwizard-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropwizard/openapi/dropwizard-health-api-openapi.yml
- filename: dropwizard-metrics-api-openapi.yml
  format: yaml
  label: Dropwizard Metrics API
  slug: dropwizard-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropwizard/openapi/dropwizard-metrics-api-openapi.yml
- filename: dropwizard-tasks-api-openapi.yml
  format: yaml
  label: Dropwizard Tasks API
  slug: dropwizard-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropwizard/openapi/dropwizard-tasks-api-openapi.yml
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
  domain: dropwizard.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 11:01:07 2027 GMT
  host: www.dropwizard.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dropwizard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dropwizard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Dropwizard
provider_slug: dropwizard
slug: dropwizard-domain-security
source_filename: dropwizard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dropwizard.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:01:07 2027 GMT\n  hsts: false\ndomains:\n- domain: dropwizard.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dropwizard/security/dropwizard-domain-security.yml
summary_line: TLSv1.3
tags:
- API Development
- Framework
- Java
- Microservices
- REST
- Web Services
---
