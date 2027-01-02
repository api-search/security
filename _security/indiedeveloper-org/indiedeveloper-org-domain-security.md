---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: indiedeveloper.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 05:25:39 2027 GMT
  host: www.indiedeveloper.org
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IndieDeveloper.org Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IndieDeveloper.org, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: IndieDeveloper.org
provider_slug: indiedeveloper-org
slug: indiedeveloper-org-domain-security
source_filename: indiedeveloper-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.indiedeveloper.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 05:25:39 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: indiedeveloper.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indiedeveloper-org/security/indiedeveloper-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Indie
- Gaming
- Community
- Developers
- Marketplace
---
