---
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
  domain: liverpool.ac.uk
  mta_sts: true
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: www.liverpool.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: livrepository.liverpool.ac.uk
  https: false
  https_record:
    present: false
- cert_expires: May 16 23:59:59 2027 GMT
  host: datacat.liverpool.ac.uk
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Liverpool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Liverpool, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: University of Liverpool
provider_slug: university-of-liverpool
slug: university-of-liverpool-domain-security
source_filename: university-of-liverpool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.liverpool.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: livrepository.liverpool.ac.uk\n  https_record:\n    present: false\n  https: false\n- host: datacat.liverpool.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: liverpool.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-liverpool/security/university-of-liverpool-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Russell Group
- United Kingdom
- Research
- Research Repository
- Research Data
- Open Access
- OAI-PMH
- EPrints
- Identity Federation
- Library
- Metadata
---
