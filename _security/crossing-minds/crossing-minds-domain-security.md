---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crossingminds.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: www.crossingminds.com
  https: false
  https_record:
    present: false
- cert_expires: May 15 06:58:43 2027 GMT
  host: docs.api.crossingminds.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.crossingminds.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''api.crossin'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Crossing Minds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crossing Minds, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crossing Minds
provider_slug: crossing-minds
slug: crossing-minds-domain-security
source_filename: crossing-minds-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crossingminds.com\n  https_record:\n    present: false\n  https: false\n- host: docs.api.crossingminds.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 06:58:43 2027 GMT\n  hsts: null\n- host: api.crossingminds.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''api.crossin'\n  hsts: null\ndomains:\n- domain: crossingminds.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crossing-minds/security/crossing-minds-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Recommendations
- Personalization
- Machine Learning
- Recommender System
- Retrieval
- E-Commerce
---
