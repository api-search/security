---
api_specs:
- filename: defense-health-agency-openapi.yml
  format: yaml
  label: MHS Genesis SMART on FHIR API
  slug: mhs-genesis-smart-on-fhir
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defense-health-agency/openapi/defense-health-agency-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "entrust.net"
  - 128 issue "identrust.com"
  - 128 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: health.mil
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Dec 18 23:59:59 2026 GMT
  host: www.health.mil
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Defense Health Agency Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Defense Health Agency, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Defense Health Agency
provider_slug: defense-health-agency
slug: defense-health-agency-domain-security
source_filename: defense-health-agency-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.health.mil\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 18 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: health.mil\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 128 issue \"entrust.net\"\n  - 128 issue \"identrust.com\"\n  - 128 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/defense-health-agency/security/defense-health-agency-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Defense
- Department of Defense
- Health
- Military Health System
- MHS Genesis
- FHIR
- Health IT
---
