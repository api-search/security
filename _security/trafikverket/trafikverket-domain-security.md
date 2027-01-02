---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "telia.com"
  - 0 issue "telia.se"
  - 0 issuewild "telia.se"
  - 0 issuewild "telia.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: trafikverket.se
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Feb  2 08:53:40 2027 GMT
  host: www.trafikverket.se
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trafikverket Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trafikverket, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Trafikverket
provider_slug: trafikverket
slug: trafikverket-domain-security
source_filename: trafikverket-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trafikverket.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 08:53:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trafikverket.se\n  dnssec: true\n  caa:\n  - 0 issue \"telia.com\"\n  - 0 issue \"telia.se\"\n  - 0 issuewild \"telia.se\"\n  - 0 issuewild \"telia.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trafikverket/security/trafikverket-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Transport
- Government
- Sweden
- Infrastructure
---
