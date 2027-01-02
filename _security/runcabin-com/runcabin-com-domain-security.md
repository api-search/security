---
api_specs:
- filename: runcabin-com-agentapi-api-openapi.yml
  format: yaml
  label: RunCabin Agent API
  slug: runcabin-com-agentapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcabin-com/openapi/runcabin-com-agentapi-api-openapi.yml
- filename: runcabin-com-agentlogin-api-openapi.yml
  format: yaml
  label: RunCabin Agent Login API
  slug: runcabin-com-agentlogin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcabin-com/openapi/runcabin-com-agentlogin-api-openapi.yml
- filename: runcabin-com-agentplanapi-api-openapi.yml
  format: yaml
  label: RunCabin Agent Plan API
  slug: runcabin-com-agentplanapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcabin-com/openapi/runcabin-com-agentplanapi-api-openapi.yml
- filename: runcabin-com-agentportapi-api-openapi.yml
  format: yaml
  label: RunCabin Agent Port API
  slug: runcabin-com-agentportapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcabin-com/openapi/runcabin-com-agentportapi-api-openapi.yml
- filename: runcabin-com-instantpublish-api-openapi.yml
  format: yaml
  label: RunCabin Instant Publish API
  slug: runcabin-com-instantpublish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcabin-com/openapi/runcabin-com-instantpublish-api-openapi.yml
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
  domain: runcabin.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 22:22:59 2027 GMT
  host: runcabin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 01:03:37 2027 GMT
  host: dev.runcabin.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RunCabin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RunCabin, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RunCabin
provider_slug: runcabin-com
slug: runcabin-com-domain-security
source_filename: runcabin-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runcabin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:22:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.runcabin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 01:03:37 2027 GMT\n  hsts: false\ndomains:\n- domain: runcabin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runcabin-com/security/runcabin-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Small Business
- Web Development
- AI Builder
- Software-as-a-Service
- Marketing
---
