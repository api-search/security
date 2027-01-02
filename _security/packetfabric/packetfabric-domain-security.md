---
api_specs:
- filename: packetfabric-core-openapi-generated.yml
  format: yaml
  label: PacketFabric core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetfabric/openapi/_ae-authored/packetfabric-core-openapi-generated.yml
- filename: packetfabric-examples-openapi-generated.yml
  format: yaml
  label: PacketFabric examples API
  slug: examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetfabric/openapi/_ae-authored/packetfabric-examples-openapi-generated.yml
- filename: packetfabric-v2-openapi-generated.yml
  format: yaml
  label: PacketFabric v2 API
  slug: v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetfabric/openapi/_ae-authored/packetfabric-v2-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: packetfabric.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - slack
  - twilio
hosts:
- cert_expires: Mar  7 08:43:25 2027 GMT
  host: packetfabric.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PacketFabric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PacketFabric, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PacketFabric
provider_slug: packetfabric
slug: packetfabric-domain-security
source_filename: packetfabric-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: packetfabric.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:43:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: packetfabric.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/packetfabric/security/packetfabric-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Networking
- Cloud
- Infrastructure
---
