---
api_specs:
- filename: mediaframe-me-actors-api-openapi.yml
  format: yaml
  label: MediaFrame Actors API
  slug: mediaframe-me-actors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-actors-api-openapi.yml
- filename: mediaframe-me-coverage-api-openapi.yml
  format: yaml
  label: MediaFrame Coverage API
  slug: mediaframe-me-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-coverage-api-openapi.yml
- filename: mediaframe-me-datasets-api-openapi.yml
  format: yaml
  label: MediaFrame Datasets API
  slug: mediaframe-me-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-datasets-api-openapi.yml
- filename: mediaframe-me-editorial-api-openapi.yml
  format: yaml
  label: MediaFrame Editorial API
  slug: mediaframe-me-editorial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-editorial-api-openapi.yml
- filename: mediaframe-me-flow-api-openapi.yml
  format: yaml
  label: MediaFrame Flow API
  slug: mediaframe-me-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-flow-api-openapi.yml
- filename: mediaframe-me-framers-api-openapi.yml
  format: yaml
  label: MediaFrame Framers API
  slug: mediaframe-me-framers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-framers-api-openapi.yml
- filename: mediaframe-me-framing-api-openapi.yml
  format: yaml
  label: MediaFrame Framing API
  slug: mediaframe-me-framing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-framing-api-openapi.yml
- filename: mediaframe-me-outlet-framing-api-openapi.yml
  format: yaml
  label: MediaFrame Outlet Framing API
  slug: mediaframe-me-outlet-framing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-outlet-framing-api-openapi.yml
- filename: mediaframe-me-people-api-openapi.yml
  format: yaml
  label: MediaFrame People API
  slug: mediaframe-me-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-people-api-openapi.yml
- filename: mediaframe-me-pieces-api-openapi.yml
  format: yaml
  label: MediaFrame Pieces API
  slug: mediaframe-me-pieces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-pieces-api-openapi.yml
- filename: mediaframe-me-propagation-api-openapi.yml
  format: yaml
  label: MediaFrame Propagation API
  slug: mediaframe-me-propagation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-propagation-api-openapi.yml
- filename: mediaframe-me-pulse-api-openapi.yml
  format: yaml
  label: MediaFrame Pulse API
  slug: mediaframe-me-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-pulse-api-openapi.yml
- filename: mediaframe-me-rhetoric-api-openapi.yml
  format: yaml
  label: MediaFrame Rhetoric API
  slug: mediaframe-me-rhetoric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-rhetoric-api-openapi.yml
- filename: mediaframe-me-series-api-openapi.yml
  format: yaml
  label: MediaFrame Series API
  slug: mediaframe-me-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-series-api-openapi.yml
- filename: mediaframe-me-signals-api-openapi.yml
  format: yaml
  label: MediaFrame Signals API
  slug: mediaframe-me-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-signals-api-openapi.yml
- filename: mediaframe-me-snapshot-api-openapi.yml
  format: yaml
  label: MediaFrame Snapshot API
  slug: mediaframe-me-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-snapshot-api-openapi.yml
- filename: mediaframe-me-trajectories-api-openapi.yml
  format: yaml
  label: MediaFrame Trajectories API
  slug: mediaframe-me-trajectories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-trajectories-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mediaframe.me
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: mediaframe.me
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MediaFrame Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MediaFrame, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: MediaFrame
provider_slug: mediaframe-me
slug: mediaframe-me-domain-security
source_filename: mediaframe-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mediaframe.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: mediaframe.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mediaframe-me/security/mediaframe-me-domain-security.yml
summary_line: TLSv1.3
tags:
- Media Intelligence
- Narrative Analysis
- Influence Mapping
- Early Signal Detection
- Public Discourse
- Risk Analysis
---
