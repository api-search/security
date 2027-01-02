---
api_specs:
- filename: helidon-health-api-openapi.yml
  format: yaml
  label: Helidon Health API
  slug: helidon-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helidon/openapi/helidon-health-api-openapi.yml
- filename: helidon-info-api-openapi.yml
  format: yaml
  label: Helidon Info API
  slug: helidon-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helidon/openapi/helidon-info-api-openapi.yml
- filename: helidon-metrics-api-openapi.yml
  format: yaml
  label: Helidon Metrics API
  slug: helidon-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helidon/openapi/helidon-metrics-api-openapi.yml
- filename: helidon-open-api-api-openapi.yml
  format: yaml
  label: Helidon Open API
  slug: helidon-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helidon/openapi/helidon-open-api-api-openapi.yml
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
  domain: helidon.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 17 22:49:57 2027 GMT
  host: helidon.io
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
name: Helidon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Helidon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Helidon
provider_slug: helidon
slug: helidon-domain-security
source_filename: helidon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: helidon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 22:49:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: helidon.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/helidon/security/helidon-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud-Native
- Framework
- Java
- Micro Profile
- Microservices
- Oracle
- Reactive
---
