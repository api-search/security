---
api_specs:
- filename: orchesty-2.0-openapi-generated.yml
  format: yaml
  label: Orchesty.io 2.0 API
  slug: 2.0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orchesty/openapi/_ae-authored/orchesty-2.0-openapi-generated.yml
- filename: orchesty-3.0-openapi-generated.yml
  format: yaml
  label: Orchesty.io 3.0 API
  slug: 3.0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orchesty/openapi/_ae-authored/orchesty-3.0-openapi-generated.yml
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
  domain: orchesty.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 07:10:49 2027 GMT
  host: orchesty.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Orchesty.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orchesty.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Orchesty.io
provider_slug: orchesty
slug: orchesty-domain-security
source_filename: orchesty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orchesty.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:10:49 2027 GMT\n  hsts: false\ndomains:\n- domain: orchesty.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orchesty/security/orchesty-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Integration
- Platform
- Automation
- Artificial Intelligence
- Open Source
---
