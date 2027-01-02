---
api_specs:
- filename: defectdojo-openapi-generated.yml
  format: yaml
  label: DefectDojo API
  slug: defectdojo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defectdojo/openapi/_ae-authored/defectdojo-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: defectdojo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  3 20:27:19 2027 GMT
  host: defectdojo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 02:17:49 2027 GMT
  host: docs.defectdojo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DefectDojo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DefectDojo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DefectDojo
provider_slug: defectdojo
slug: defectdojo-domain-security
source_filename: defectdojo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: defectdojo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 20:27:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.defectdojo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 02:17:49 2027 GMT\n  hsts: false\ndomains:\n- domain: defectdojo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/defectdojo/security/defectdojo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vulnerability Management
- Application Security
- DevSecOps
- Compliance
- Penetration Testing
- SOC
- psirt
- Cloud Security
---
