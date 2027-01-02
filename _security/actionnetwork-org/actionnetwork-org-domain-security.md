---
api_specs:
- filename: actionnetwork-org-v2-openapi-generated.yml
  format: yaml
  label: Action Network API
  slug: action-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionnetwork-org/openapi/_ae-authored/actionnetwork-org-v2-openapi-generated.yml
- filename: actionnetwork-org-v1-openapi-generated.yml
  format: yaml
  label: Action Network API v1 (deprecated)
  slug: v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionnetwork-org/openapi/_ae-authored/actionnetwork-org-v1-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: actionnetwork.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Mar 27 11:24:48 2027 GMT
  host: actionnetwork.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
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
name: Action Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Action Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Action Network
provider_slug: actionnetwork-org
slug: actionnetwork-org-domain-security
source_filename: actionnetwork-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: actionnetwork.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 11:24:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: actionnetwork.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/actionnetwork-org/security/actionnetwork-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Organizing
- Nonprofit
- Advocacy
- Fundraising
- Email Marketing
- Petitions
- Events
- OSDI
- HAL
---
