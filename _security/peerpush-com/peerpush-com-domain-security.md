---
api_specs:
- filename: peerpush-com-alternatives-api-openapi.yml
  format: yaml
  label: PeerPush Alternatives API
  slug: peerpush-com-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-alternatives-api-openapi.yml
- filename: peerpush-com-compare-api-openapi.yml
  format: yaml
  label: PeerPush Compare API
  slug: peerpush-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-compare-api-openapi.yml
- filename: peerpush-com-discovery-api-openapi.yml
  format: yaml
  label: PeerPush Discovery API
  slug: peerpush-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-discovery-api-openapi.yml
- filename: peerpush-com-products-api-openapi.yml
  format: yaml
  label: PeerPush Products API
  slug: peerpush-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-products-api-openapi.yml
- filename: peerpush-com-taxonomy-api-openapi.yml
  format: yaml
  label: PeerPush Taxonomy API
  slug: peerpush-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-taxonomy-api-openapi.yml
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
  domain: peerpush.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 26 23:29:37 2027 GMT
  host: peerpush.com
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
name: PeerPush Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PeerPush, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PeerPush
provider_slug: peerpush-com
slug: peerpush-com-domain-security
source_filename: peerpush-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peerpush.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:29:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: peerpush.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peerpush-com/security/peerpush-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Discovery
- Artificial Intelligence
- Directory
- Platform
- Community
---
