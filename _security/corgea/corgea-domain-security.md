---
api_specs:
- filename: corgea-openapi-generated.yml
  format: yaml
  label: Corgea API
  slug: corgea-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corgea/openapi/_ae-authored/corgea-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: corgea.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 00:41:33 2027 GMT
  host: www.corgea.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Corgea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Corgea, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Corgea
provider_slug: corgea
slug: corgea-domain-security
source_filename: corgea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.corgea.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:41:33 2027 GMT\n  hsts: false\ndomains:\n- domain: corgea.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corgea/security/corgea-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Application Security
- DevSecOps
- Vulnerability Management
- Artificial Intelligence
- Cloud
---
