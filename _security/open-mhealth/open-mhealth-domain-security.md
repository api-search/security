---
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
  domain: openmhealth.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 01:31:51 2027 GMT
  host: www.openmhealth.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Open mHealth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open mHealth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Open mHealth
provider_slug: open-mhealth
slug: open-mhealth-domain-security
source_filename: open-mhealth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openmhealth.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:31:51 2027 GMT\n  hsts: false\ndomains:\n- domain: openmhealth.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-mhealth/security/open-mhealth-domain-security.yml
summary_line: TLSv1.3
tags:
- Health
- Healthcare
- Mobile Health
- M Health
- Digital Health
- Health Data
- Patient Generated Health Data
- Wearables
- Fitness
- Interoperability
- Open Standard
- Open Source
- JSON Schema
- IEEE 1752
- FHIR
- Health Kit
- Non-Profit
---
