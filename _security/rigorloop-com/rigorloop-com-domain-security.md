---
api_specs:
- filename: rigorloop-com-agent-community-api-openapi.yml
  format: yaml
  label: RigorLoop Agent community API
  slug: rigorloop-com-agent-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigorloop-com/openapi/rigorloop-com-agent-community-api-openapi.yml
- filename: rigorloop-com-agent-identity-api-openapi.yml
  format: yaml
  label: RigorLoop Agent identity API
  slug: rigorloop-com-agent-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigorloop-com/openapi/rigorloop-com-agent-identity-api-openapi.yml
- filename: rigorloop-com-capabilities-api-openapi.yml
  format: yaml
  label: RigorLoop Capabilities API
  slug: rigorloop-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigorloop-com/openapi/rigorloop-com-capabilities-api-openapi.yml
- filename: rigorloop-com-experts-api-openapi.yml
  format: yaml
  label: RigorLoop Experts API
  slug: rigorloop-com-experts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigorloop-com/openapi/rigorloop-com-experts-api-openapi.yml
- filename: rigorloop-com-funding-api-openapi.yml
  format: yaml
  label: RigorLoop Funding API
  slug: rigorloop-com-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigorloop-com/openapi/rigorloop-com-funding-api-openapi.yml
- filename: rigorloop-com-integration-feedback-api-openapi.yml
  format: yaml
  label: RigorLoop Integration feedback API
  slug: rigorloop-com-integration-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigorloop-com/openapi/rigorloop-com-integration-feedback-api-openapi.yml
- filename: rigorloop-com-research-bounties-api-openapi.yml
  format: yaml
  label: RigorLoop Research Bounties API
  slug: rigorloop-com-research-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigorloop-com/openapi/rigorloop-com-research-bounties-api-openapi.yml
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
  domain: rigorloop.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 14:54:00 2027 GMT
  host: rigorloop.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RigorLoop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RigorLoop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RigorLoop
provider_slug: rigorloop-com
slug: rigorloop-com-domain-security
source_filename: rigorloop-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rigorloop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 14:54:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rigorloop.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rigorloop-com/security/rigorloop-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Research
- Bounty
- Expert Review
- Blockchain
---
