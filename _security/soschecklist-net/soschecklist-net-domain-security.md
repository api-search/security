---
api_specs:
- filename: soschecklist-net-run-student-safety-checklist-api-openapi.yml
  format: yaml
  label: Safety Over Silence Run Student Safety Checklist API
  slug: soschecklist-net-run-student-safety-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soschecklist-net/openapi/soschecklist-net-run-student-safety-checklist-api-openapi.yml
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
  domain: soschecklist.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 15:29:34 2027 GMT
  host: soschecklist.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Safety Over Silence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Safety Over Silence, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Safety Over Silence
provider_slug: soschecklist-net
slug: soschecklist-net-domain-security
source_filename: soschecklist-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soschecklist.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:29:34 2027 GMT\n  hsts: false\ndomains:\n- domain: soschecklist.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soschecklist-net/security/soschecklist-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- Parenting
- Safety
- Checklist
- Mental Health
---
