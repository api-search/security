---
api_specs:
- filename: boltz-admin-api-openapi.yml
  format: yaml
  label: Boltz Admin API
  slug: boltz-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-admin-api-openapi.yml
- filename: boltz-auth-api-openapi.yml
  format: yaml
  label: Boltz Auth API
  slug: boltz-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-auth-api-openapi.yml
- filename: boltz-cli-api-openapi.yml
  format: yaml
  label: Boltz CLI API
  slug: boltz-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-cli-api-openapi.yml
- filename: boltz-predictions-api-openapi.yml
  format: yaml
  label: Boltz Predictions API
  slug: boltz-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-predictions-api-openapi.yml
- filename: boltz-protein-api-openapi.yml
  format: yaml
  label: Boltz Protein API
  slug: boltz-protein-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-protein-api-openapi.yml
- filename: boltz-share-links-api-openapi.yml
  format: yaml
  label: Boltz Share Links API
  slug: boltz-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-share-links-api-openapi.yml
- filename: boltz-small-molecule-api-openapi.yml
  format: yaml
  label: Boltz Small Molecule API
  slug: boltz-small-molecule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-small-molecule-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: boltz.bio
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar  3 19:15:06 2027 GMT
  host: boltz.bio
  hsts: false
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
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: api.boltz.bio
  hsts: true
  hsts_max_age: 15778800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Boltz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boltz, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Boltz
provider_slug: boltz
slug: boltz-domain-security
source_filename: boltz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boltz.bio\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 19:15:06 2027 GMT\n  hsts: false\n- host: api.boltz.bio\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15778800\ndomains:\n- domain: boltz.bio\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boltz/security/boltz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Digital Biology
- Drug Discovery
- Artificial Intelligence
- Machine Learning
- Protein Design
- Structure Prediction
- Life Sciences
- Compute
---
