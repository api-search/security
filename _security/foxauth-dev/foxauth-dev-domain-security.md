---
api_specs:
- filename: foxauth-dev-openapi-generated.yml
  format: yaml
  label: foxauth-dev API
  slug: foxauth-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxauth-dev/openapi/_ae-authored/foxauth-dev-openapi-generated.yml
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
  domain: foxauth.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 05:10:50 2027 GMT
  host: foxauth.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: foxauth-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for foxauth-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: foxauth-dev
provider_slug: foxauth-dev
slug: foxauth-dev-domain-security
source_filename: foxauth-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foxauth.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:10:50 2027 GMT\n  hsts: false\ndomains:\n- domain: foxauth.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foxauth-dev/security/foxauth-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Authorization
- OAuth
- OpenID Connect
- Identity and Access Management
- AI Agents
- MCP
---
