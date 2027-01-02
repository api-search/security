---
api_specs:
- filename: terminal-telematics-applications-api-openapi.yml
  format: yaml
  label: Terminal Applications API
  slug: terminal-telematics-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-applications-api-openapi.yml
- filename: terminal-telematics-authentication-api-openapi.yml
  format: yaml
  label: Terminal Authentication API
  slug: terminal-telematics-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-authentication-api-openapi.yml
- filename: terminal-telematics-connections-api-openapi.yml
  format: yaml
  label: Terminal Connections API
  slug: terminal-telematics-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-connections-api-openapi.yml
- filename: terminal-telematics-data-management-api-openapi.yml
  format: yaml
  label: Terminal Data Management API
  slug: terminal-telematics-data-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-data-management-api-openapi.yml
- filename: terminal-telematics-devices-api-openapi.yml
  format: yaml
  label: Terminal Devices API
  slug: terminal-telematics-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-devices-api-openapi.yml
- filename: terminal-telematics-drivers-api-openapi.yml
  format: yaml
  label: Terminal Drivers API
  slug: terminal-telematics-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-drivers-api-openapi.yml
- filename: terminal-telematics-fault-codes-api-openapi.yml
  format: yaml
  label: Terminal Fault Codes API
  slug: terminal-telematics-fault-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-fault-codes-api-openapi.yml
- filename: terminal-telematics-groups-api-openapi.yml
  format: yaml
  label: Terminal Groups API
  slug: terminal-telematics-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-groups-api-openapi.yml
- filename: terminal-telematics-hours-of-service-api-openapi.yml
  format: yaml
  label: Terminal Hours of Service API
  slug: terminal-telematics-hours-of-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-hours-of-service-api-openapi.yml
- filename: terminal-telematics-ifta-api-openapi.yml
  format: yaml
  label: Terminal IFTA API
  slug: terminal-telematics-ifta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-ifta-api-openapi.yml
- filename: terminal-telematics-issues-api-openapi.yml
  format: yaml
  label: Terminal Issues API
  slug: terminal-telematics-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-issues-api-openapi.yml
- filename: terminal-telematics-link-api-openapi.yml
  format: yaml
  label: Terminal Link API
  slug: terminal-telematics-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-link-api-openapi.yml
- filename: terminal-telematics-providers-api-openapi.yml
  format: yaml
  label: Terminal Providers API
  slug: terminal-telematics-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-providers-api-openapi.yml
- filename: terminal-telematics-safety-api-openapi.yml
  format: yaml
  label: Terminal Safety API
  slug: terminal-telematics-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-safety-api-openapi.yml
- filename: terminal-telematics-trailers-api-openapi.yml
  format: yaml
  label: Terminal Trailers API
  slug: terminal-telematics-trailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-trailers-api-openapi.yml
- filename: terminal-telematics-trips-api-openapi.yml
  format: yaml
  label: Terminal Trips API
  slug: terminal-telematics-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-trips-api-openapi.yml
- filename: terminal-telematics-usage-api-openapi.yml
  format: yaml
  label: Terminal Usage API
  slug: terminal-telematics-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-usage-api-openapi.yml
- filename: terminal-telematics-vehicle-utilization-api-openapi.yml
  format: yaml
  label: Terminal Vehicle Utilization API
  slug: terminal-telematics-vehicle-utilization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-vehicle-utilization-api-openapi.yml
- filename: terminal-telematics-vehicles-api-openapi.yml
  format: yaml
  label: Terminal Vehicles API
  slug: terminal-telematics-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-vehicles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: withterminal.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - notion
hosts:
- cert_expires: Feb  9 21:14:05 2027 GMT
  host: withterminal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 09:31:36 2027 GMT
  host: docs.withterminal.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: api.withterminal.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Terminal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Terminal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Terminal
provider_slug: terminal-telematics
slug: terminal-telematics-domain-security
source_filename: terminal-telematics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: withterminal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:14:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.withterminal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:31:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.withterminal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: withterminal.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/terminal-telematics/security/terminal-telematics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Telematics
- Data
- Fleet Management
- Insurance
---
