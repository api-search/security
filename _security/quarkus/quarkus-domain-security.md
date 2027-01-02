---
api_specs:
- filename: quarkus-dev-ui-api-openapi.yml
  format: yaml
  label: Quarkus Dev UI API
  slug: quarkus-dev-ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quarkus/openapi/quarkus-dev-ui-api-openapi.yml
- filename: quarkus-health-api-openapi.yml
  format: yaml
  label: Quarkus Health API
  slug: quarkus-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quarkus/openapi/quarkus-health-api-openapi.yml
- filename: quarkus-info-api-openapi.yml
  format: yaml
  label: Quarkus Info API
  slug: quarkus-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quarkus/openapi/quarkus-info-api-openapi.yml
- filename: quarkus-metrics-api-openapi.yml
  format: yaml
  label: Quarkus Metrics API
  slug: quarkus-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quarkus/openapi/quarkus-metrics-api-openapi.yml
- filename: quarkus-open-api-api-openapi.yml
  format: yaml
  label: Quarkus Open API
  slug: quarkus-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quarkus/openapi/quarkus-open-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quarkus.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 07:07:49 2027 GMT
  host: quarkus.io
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
name: Quarkus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quarkus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quarkus
provider_slug: quarkus
slug: quarkus-domain-security
source_filename: quarkus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quarkus.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:07:49 2027 GMT\n  hsts: false\ndomains:\n- domain: quarkus.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quarkus/security/quarkus-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud-Native
- Framework
- GraalVM
- Java
- Kubernetes
- Microservices
- Serverless
---
