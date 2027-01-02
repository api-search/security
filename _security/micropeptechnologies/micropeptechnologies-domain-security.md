---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: micro-pep.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan 11 06:04:02 2027 GMT
  host: www.micro-pep.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Micropeptechnologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Micropeptechnologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Micropeptechnologies
provider_slug: micropeptechnologies
slug: micropeptechnologies-domain-security
source_filename: micropeptechnologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.micro-pep.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 11 06:04:02 2027 GMT\n  hsts: false\ndomains:\n- domain: micro-pep.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/micropeptechnologies/security/micropeptechnologies-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Agriculture
- Crop Protection
- AI‑Driven Discovery
---
