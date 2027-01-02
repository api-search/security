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
  domain: parentcenterhub.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 02:26:44 2027 GMT
  host: www.parentcenterhub.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Center for Parent Information and Resources Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Center for Parent Information and Resources, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Center for Parent Information and Resources
provider_slug: center-for-parent-information-and-resources
slug: center-for-parent-information-and-resources-domain-security
source_filename: center-for-parent-information-and-resources-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.parentcenterhub.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 02:26:44 2027 GMT\n  hsts: false\ndomains:\n- domain: parentcenterhub.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/center-for-parent-information-and-resources/security/center-for-parent-information-and-resources-domain-security.yml
summary_line: TLSv1.3
tags:
- Disability
- Education
- Families
- Federal Government
- Parent Centers
- Parent Training
- Parents
- Special Needs
---
