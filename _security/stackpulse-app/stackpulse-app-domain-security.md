---
api_specs:
- filename: stackpulse-app-dashboards-api-openapi.yml
  format: yaml
  label: Stackpulse Dashboards API
  slug: stackpulse-app-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackpulse-app/openapi/stackpulse-app-dashboards-api-openapi.yml
- filename: stackpulse-app-me-api-openapi.yml
  format: yaml
  label: Stackpulse Me API
  slug: stackpulse-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackpulse-app/openapi/stackpulse-app-me-api-openapi.yml
- filename: stackpulse-app-monitors-api-openapi.yml
  format: yaml
  label: Stackpulse Monitors API
  slug: stackpulse-app-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackpulse-app/openapi/stackpulse-app-monitors-api-openapi.yml
- filename: stackpulse-app-outages-api-openapi.yml
  format: yaml
  label: Stackpulse Outages API
  slug: stackpulse-app-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackpulse-app/openapi/stackpulse-app-outages-api-openapi.yml
- filename: stackpulse-app-services-api-openapi.yml
  format: yaml
  label: Stackpulse Services API
  slug: stackpulse-app-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackpulse-app/openapi/stackpulse-app-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stackpulse.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 15:08:55 2027 GMT
  host: stackpulse.app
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
name: Stackpulse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stackpulse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stackpulse
provider_slug: stackpulse-app
slug: stackpulse-app-domain-security
source_filename: stackpulse-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stackpulse.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 15:08:55 2027 GMT\n  hsts: false\ndomains:\n- domain: stackpulse.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stackpulse-app/security/stackpulse-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Status Monitoring
- Software-as-a-Service
- Dashboards
- Uptime
- Incident Management
---
