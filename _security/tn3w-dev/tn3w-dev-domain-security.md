---
api_specs:
- filename: tn3w-dev-any-address-api-openapi.yml
  format: yaml
  label: TN3W Any address API
  slug: tn3w-dev-any-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-any-address-api-openapi.yml
- filename: tn3w-dev-connect-the-dots-api-openapi.yml
  format: yaml
  label: TN3W Connect the dots API
  slug: tn3w-dev-connect-the-dots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-connect-the-dots-api-openapi.yml
- filename: tn3w-dev-day-api-openapi.yml
  format: yaml
  label: TN3W Day API
  slug: tn3w-dev-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-day-api-openapi.yml
- filename: tn3w-dev-hour-api-openapi.yml
  format: yaml
  label: TN3W Hour API
  slug: tn3w-dev-hour-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-hour-api-openapi.yml
- filename: tn3w-dev-minute-api-openapi.yml
  format: yaml
  label: TN3W Minute API
  slug: tn3w-dev-minute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-minute-api-openapi.yml
- filename: tn3w-dev-probe-api-openapi.yml
  format: yaml
  label: TN3W Probe API
  slug: tn3w-dev-probe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-probe-api-openapi.yml
- filename: tn3w-dev-robots-txt-api-openapi.yml
  format: yaml
  label: TN3W Robots.txt API
  slug: tn3w-dev-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-robots-txt-api-openapi.yml
- filename: tn3w-dev-status-api-openapi.yml
  format: yaml
  label: TN3W Status API
  slug: tn3w-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-status-api-openapi.yml
- filename: tn3w-dev-traffic-day-api-openapi.yml
  format: yaml
  label: TN3W Traffic Day API
  slug: tn3w-dev-traffic-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-traffic-day-api-openapi.yml
- filename: tn3w-dev-traffic-hour-api-openapi.yml
  format: yaml
  label: TN3W Traffic Hour API
  slug: tn3w-dev-traffic-hour-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-traffic-hour-api-openapi.yml
- filename: tn3w-dev-user-agents-api-openapi.yml
  format: yaml
  label: TN3W User agents API
  slug: tn3w-dev-user-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-user-agents-api-openapi.yml
- filename: tn3w-dev-world-api-openapi.yml
  format: yaml
  label: TN3W World API
  slug: tn3w-dev-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-world-api-openapi.yml
- filename: tn3w-dev-your-address-api-openapi.yml
  format: yaml
  label: TN3W Your address API
  slug: tn3w-dev-your-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-your-address-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tn3w.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 11:41:01 2027 GMT
  host: tn3w.dev
  hsts: true
  hsts_max_age: 31536000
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
name: TN3W Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TN3W, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TN3W
provider_slug: tn3w-dev
slug: tn3w-dev-domain-security
source_filename: tn3w-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tn3w.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 11:41:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tn3w.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tn3w-dev/security/tn3w-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- IP Intelligence
- Geolocation
- DNS
- User Agents
- Bot Detection
- Threat Intelligence
- MCP
- Open Source
- Networking
---
