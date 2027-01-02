---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "harica.gr"
  - 0 issue "pki.dfn.de"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gfz.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
hosts:
- cert_expires: May 10 11:36:26 2027 GMT
  host: www.gfz.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GFZ Potsdam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GFZ Potsdam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GFZ Potsdam
provider_slug: gfz-potsdam
slug: gfz-potsdam-domain-security
source_filename: gfz-potsdam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gfz.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 11:36:26 2027 GMT\n  hsts: false\ndomains:\n- domain: gfz.de\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issue \"pki.dfn.de\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gfz-potsdam/security/gfz-potsdam-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Geosciences
- Research
- Data
- Earth Science
---
