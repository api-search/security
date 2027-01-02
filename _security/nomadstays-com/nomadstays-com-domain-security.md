---
api_specs:
- filename: nomadstays-com-amenities-api-openapi.yml
  format: yaml
  label: Nomad Stays Amenities API
  slug: nomadstays-com-amenities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-amenities-api-openapi.yml
- filename: nomadstays-com-availability-api-openapi.yml
  format: yaml
  label: Nomad Stays Availability API
  slug: nomadstays-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-availability-api-openapi.yml
- filename: nomadstays-com-health-api-openapi.yml
  format: yaml
  label: Nomad Stays Health API
  slug: nomadstays-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-health-api-openapi.yml
- filename: nomadstays-com-lifestyles-api-openapi.yml
  format: yaml
  label: Nomad Stays Lifestyles API
  slug: nomadstays-com-lifestyles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-lifestyles-api-openapi.yml
- filename: nomadstays-com-mcp-api-openapi.yml
  format: yaml
  label: Nomad Stays MCP API
  slug: nomadstays-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-mcp-api-openapi.yml
- filename: nomadstays-com-stays-api-openapi.yml
  format: yaml
  label: Nomad Stays Stays API
  slug: nomadstays-com-stays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomadstays-com/openapi/nomadstays-com-stays-api-openapi.yml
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
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nomadstays.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar 10 05:24:35 2027 GMT
  host: nomadstays.com
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb 23 07:40:53 2027 GMT
  host: www.nomadstays.com
  hsts: true
  hsts_max_age: 2592000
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
- host: dev-mcp.nomadstays.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nomad Stays Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nomad Stays, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Nomad Stays
provider_slug: nomadstays-com
slug: nomadstays-com-domain-security
source_filename: nomadstays-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nomadstays.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 05:24:35 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.nomadstays.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:40:53 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: dev-mcp.nomadstays.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nomadstays.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nomadstays-com/security/nomadstays-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Digital Nomad Accommodation
- Co-Living
- Workcation
- Travel Booking Platform
- Wi‑Fi Verified
---
