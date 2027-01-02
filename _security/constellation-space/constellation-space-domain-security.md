---
api_specs:
- filename: constellation-space-predictions-api-openapi.yml
  format: yaml
  label: Constellation Space Predictions API
  slug: constellation-space-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constellation-space/openapi/constellation-space-predictions-api-openapi.yml
- filename: constellation-space-telemetry-api-openapi.yml
  format: yaml
  label: Constellation Space Telemetry API
  slug: constellation-space-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constellation-space/openapi/constellation-space-telemetry-api-openapi.yml
- filename: constellation-space-topology-api-openapi.yml
  format: yaml
  label: Constellation Space Topology API
  slug: constellation-space-topology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/constellation-space/openapi/constellation-space-topology-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: constellation.space
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: constellation.space
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.constellation.space
  https: false
  https_record:
    present: false
- cert_expires: May 10 23:59:59 2027 GMT
  host: api.constellation.space
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Constellation Space Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Constellation Space, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Constellation Space
provider_slug: constellation-space
slug: constellation-space-domain-security
source_filename: constellation-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: constellation.space\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.constellation.space\n  https_record:\n    present: false\n  https: false\n- host: api.constellation.space\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: constellation.space\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/constellation-space/security/constellation-space-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Satellite
- Space
- Telemetry
- Machine Learning
- Fleet Operations
- Ground Segment
- Predictions
---
