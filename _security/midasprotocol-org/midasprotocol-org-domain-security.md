---
api_specs:
- filename: midasprotocol-org-agents-openapi-generated.yml
  format: yaml
  label: MIDAS Protocol agents API
  slug: agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midasprotocol-org/openapi/_ae-authored/midasprotocol-org-agents-openapi-generated.yml
- filename: midasprotocol-org-betting-openapi-generated.yml
  format: yaml
  label: MIDAS Protocol betting API
  slug: betting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midasprotocol-org/openapi/_ae-authored/midasprotocol-org-betting-openapi-generated.yml
- filename: midasprotocol-org-core-openapi-generated.yml
  format: yaml
  label: MIDAS Protocol core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midasprotocol-org/openapi/_ae-authored/midasprotocol-org-core-openapi-generated.yml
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
  domain: midasprotocol.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 06:39:24 2027 GMT
  host: midasprotocol.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 00:46:14 2027 GMT
  host: docs.midasprotocol.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 00:07:00 2027 GMT
  host: api.midasprotocol.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MIDAS Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MIDAS Protocol, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: MIDAS Protocol
provider_slug: midasprotocol-org
slug: midasprotocol-org-domain-security
source_filename: midasprotocol-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: midasprotocol.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:39:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.midasprotocol.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 00:46:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.midasprotocol.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:07:00 2027 GMT\n  hsts: null\ndomains:\n- domain: midasprotocol.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/midasprotocol-org/security/midasprotocol-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Artificial Intelligence
- Payments
- Decentralized
- Protocol
---
