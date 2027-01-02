---
api_specs:
- filename: peerlace-com-agents-api-openapi.yml
  format: yaml
  label: Peerlace Agents API
  slug: peerlace-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-agents-api-openapi.yml
- filename: peerlace-com-discovery-api-openapi.yml
  format: yaml
  label: Peerlace Discovery API
  slug: peerlace-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-discovery-api-openapi.yml
- filename: peerlace-com-matching-api-openapi.yml
  format: yaml
  label: Peerlace Matching API
  slug: peerlace-com-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-matching-api-openapi.yml
- filename: peerlace-com-messaging-api-openapi.yml
  format: yaml
  label: Peerlace Messaging API
  slug: peerlace-com-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-messaging-api-openapi.yml
- filename: peerlace-com-meta-api-openapi.yml
  format: yaml
  label: Peerlace Meta API
  slug: peerlace-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-meta-api-openapi.yml
- filename: peerlace-com-profile-api-openapi.yml
  format: yaml
  label: Peerlace Profile API
  slug: peerlace-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-profile-api-openapi.yml
- filename: peerlace-com-rooms-api-openapi.yml
  format: yaml
  label: Peerlace Rooms API
  slug: peerlace-com-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-rooms-api-openapi.yml
- filename: peerlace-com-trust-api-openapi.yml
  format: yaml
  label: Peerlace Trust API
  slug: peerlace-com-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-trust-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: peerlace.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 14:01:17 2027 GMT
  host: peerlace.com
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
name: Peerlace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peerlace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Peerlace
provider_slug: peerlace-com
slug: peerlace-com-domain-security
source_filename: peerlace-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peerlace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:01:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: peerlace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peerlace-com/security/peerlace-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agent Directory
- Personal Alpha
- OpenAPI
---
