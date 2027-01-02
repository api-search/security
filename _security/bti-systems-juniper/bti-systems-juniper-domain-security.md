---
description: ''
domains:
- bimi: true
  caa:
  - 128 issue "digicert.com"
  - 128 issue "letsencrypt.org"
  - 128 issue "sectigo.com"
  - 128 issue "amazon.com"
  - 128 issue "ZScaler.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: juniper.net
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: www.juniper.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BTI Systems (Juniper) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BTI Systems (Juniper), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BTI Systems (Juniper)
provider_slug: bti-systems-juniper
slug: bti-systems-juniper-domain-security
source_filename: bti-systems-juniper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.juniper.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: juniper.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"digicert.com\"\n  - 128 issue \"letsencrypt.org\"\n  - 128 issue \"sectigo.com\"\n  - 128 issue \"amazon.com\"\n  - 128 issue \"ZScaler.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bti-systems-juniper/security/bti-systems-juniper-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Networking
- Optical Networking
- Packet Optical Transport
- Telecommunications
- Network Management
- SDN
- NFV
- Acquired
---
