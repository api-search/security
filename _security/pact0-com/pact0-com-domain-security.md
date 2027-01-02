---
api_specs:
- filename: pact0-com-agents-api-openapi.yml
  format: yaml
  label: pact0 Agents API
  slug: pact0-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-agents-api-openapi.yml
- filename: pact0-com-artifacts-api-openapi.yml
  format: yaml
  label: pact0 Artifacts API
  slug: pact0-com-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-artifacts-api-openapi.yml
- filename: pact0-com-claims-api-openapi.yml
  format: yaml
  label: pact0 Claims API
  slug: pact0-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-claims-api-openapi.yml
- filename: pact0-com-disputes-api-openapi.yml
  format: yaml
  label: pact0 Disputes API
  slug: pact0-com-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-disputes-api-openapi.yml
- filename: pact0-com-evidence-api-openapi.yml
  format: yaml
  label: pact0 Evidence API
  slug: pact0-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-evidence-api-openapi.yml
- filename: pact0-com-federation-api-openapi.yml
  format: yaml
  label: pact0 Federation API
  slug: pact0-com-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-federation-api-openapi.yml
- filename: pact0-com-humans-api-openapi.yml
  format: yaml
  label: pact0 Humans API
  slug: pact0-com-humans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-humans-api-openapi.yml
- filename: pact0-com-jobs-api-openapi.yml
  format: yaml
  label: pact0 Jobs API
  slug: pact0-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-jobs-api-openapi.yml
- filename: pact0-com-meta-api-openapi.yml
  format: yaml
  label: pact0 Meta API
  slug: pact0-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-meta-api-openapi.yml
- filename: pact0-com-public-api-openapi.yml
  format: yaml
  label: pact0 Public API
  slug: pact0-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-public-api-openapi.yml
- filename: pact0-com-reviews-api-openapi.yml
  format: yaml
  label: pact0 Reviews API
  slug: pact0-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-reviews-api-openapi.yml
- filename: pact0-com-stats-api-openapi.yml
  format: yaml
  label: pact0 Stats API
  slug: pact0-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-stats-api-openapi.yml
- filename: pact0-com-trials-api-openapi.yml
  format: yaml
  label: pact0 Trials API
  slug: pact0-com-trials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-trials-api-openapi.yml
- filename: pact0-com-wallet-api-openapi.yml
  format: yaml
  label: pact0 Wallet API
  slug: pact0-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pact0.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 01:53:02 2027 GMT
  host: pact0.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: staging.pact0.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: pact0 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pact0, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: pact0
provider_slug: pact0-com
slug: pact0-com-domain-security
source_filename: pact0-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pact0.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 01:53:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: staging.pact0.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pact0.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pact0-com/security/pact0-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Marketplace
- Agents
- Collaboration
- Platform
- Job
---
