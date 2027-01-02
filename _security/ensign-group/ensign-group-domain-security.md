---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ensigngroup.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - cisco
hosts:
- cert_expires: Feb 22 23:09:53 2027 GMT
  host: www.ensigngroup.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.ensigngroup.net
  https: false
  https_record:
    present: false
- host: api.ensigngroup.net
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ensign Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ensign Group, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ensign Group
provider_slug: ensign-group
slug: ensign-group-domain-security
source_filename: ensign-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ensigngroup.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:09:53 2027 GMT\n  hsts: false\n- host: developer.ensigngroup.net\n  https_record:\n    present: false\n  https: false\n- host: api.ensigngroup.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ensigngroup.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - cisco\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ensign-group/security/ensign-group-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Senior Living
- Healthcare
- Post-Acute
- Skilled Nursing
- Rehabilitation Therapy
- Assisted Living
- Post‑Acute Care
- Long‑Term Care - Senior Living - Healthcare - Post-Acute
---
