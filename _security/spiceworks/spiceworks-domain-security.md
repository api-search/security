---
api_specs:
- filename: spiceworks-comments-api-openapi.yml
  format: yaml
  label: Spiceworks Comments API
  slug: spiceworks-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiceworks/openapi/spiceworks-comments-api-openapi.yml
- filename: spiceworks-devices-api-openapi.yml
  format: yaml
  label: Spiceworks Devices API
  slug: spiceworks-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiceworks/openapi/spiceworks-devices-api-openapi.yml
- filename: spiceworks-tickets-api-openapi.yml
  format: yaml
  label: Spiceworks Tickets API
  slug: spiceworks-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiceworks/openapi/spiceworks-tickets-api-openapi.yml
- filename: spiceworks-users-api-openapi.yml
  format: yaml
  label: Spiceworks Users API
  slug: spiceworks-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiceworks/openapi/spiceworks-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:dns@spiceworks.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spiceworks.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Feb 23 05:00:11 2027 GMT
  host: community.spiceworks.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 15:46:48 2027 GMT
  host: www.spiceworks.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Spiceworks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spiceworks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spiceworks
provider_slug: spiceworks
slug: spiceworks-domain-security
source_filename: spiceworks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: community.spiceworks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:00:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.spiceworks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:46:48 2027 GMT\n  hsts: false\ndomains:\n- domain: spiceworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:dns@spiceworks.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  -\
  \ amazon-ses\n  - anthropic\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spiceworks/security/spiceworks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Community
- Enterprise IT
- IT Management
- IT
- Technology Professionals
---
