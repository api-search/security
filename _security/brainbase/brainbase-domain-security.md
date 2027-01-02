---
api_specs:
- filename: brainbase-apicontract-api-openapi.yml
  format: yaml
  label: Brainbase ApiContract API
  slug: brainbase-apicontract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainbase/openapi/brainbase-apicontract-api-openapi.yml
- filename: brainbase-general-api-openapi.yml
  format: yaml
  label: Brainbase General API
  slug: brainbase-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainbase/openapi/brainbase-general-api-openapi.yml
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
  domain: brainbase.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - stripe
hosts:
- host: www.brainbase.com
  https: false
  https_record:
    present: false
- cert_expires: Mar  3 01:18:32 2027 GMT
  host: api.brainbase.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Brainbase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brainbase, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Brainbase
provider_slug: brainbase
slug: brainbase-domain-security
source_filename: brainbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brainbase.com\n  https_record:\n    present: false\n  https: false\n- host: api.brainbase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:18:32 2027 GMT\n  hsts: null\ndomains:\n- domain: brainbase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brainbase/security/brainbase-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cloud
- Intellectual Property
- Brand Licensing
- Licensing Management
- Royalties
- Contracts
- Trademarks
- Software-as-a-Service
---
