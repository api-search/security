---
api_specs:
- filename: amazon-medialive-prod-api-openapi.yml
  format: yaml
  label: Amazon MediaLive Prod API
  slug: amazon-medialive-prod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-medialive/openapi/amazon-medialive-prod-api-openapi.yml
- filename: amazon-medialive-alerts-api-openapi.yml
  format: yaml
  label: Amazon MediaLive Medialive Alerts API
  slug: amazon-medialive-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-medialive/openapi/amazon-medialive-alerts-api-openapi.yml
- filename: amazon-medialive-channelplacementgroups-api-openapi.yml
  format: yaml
  label: Amazon MediaLive Medialive Channelplacementgroups API
  slug: amazon-medialive-channelplacementgroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-medialive/openapi/amazon-medialive-channelplacementgroups-api-openapi.yml
- filename: amazon-medialive-nodes-api-openapi.yml
  format: yaml
  label: Amazon MediaLive Medialive Nodes API
  slug: amazon-medialive-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-medialive/openapi/amazon-medialive-nodes-api-openapi.yml
- filename: amazon-medialive-operations-api-openapi.yml
  format: yaml
  label: Amazon MediaLive Medialive Operations API
  slug: amazon-medialive-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-medialive/openapi/amazon-medialive-operations-api-openapi.yml
- filename: amazon-medialive-start-api-openapi.yml
  format: yaml
  label: Amazon MediaLive Medialive Start API
  slug: amazon-medialive-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-medialive/openapi/amazon-medialive-start-api-openapi.yml
- filename: amazon-medialive-stop-api-openapi.yml
  format: yaml
  label: Amazon MediaLive Medialive Stop API
  slug: amazon-medialive-stop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-medialive/openapi/amazon-medialive-stop-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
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
name: Amazon MediaLive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon MediaLive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon MediaLive
provider_slug: amazon-medialive
slug: amazon-medialive-domain-security
source_filename: amazon-medialive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-medialive/security/amazon-medialive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Broadcasting
- Media Processing
- Media
- Media Services
- Live Video Encoding
- Broadcast
- Streaming
- Cloud Computing
- Pay-as-you-go
---
