---
api_specs:
- filename: kea-openapi-generated.yml
  format: yaml
  label: Kea DHCP API
  slug: kea-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kea/openapi/_ae-authored/kea-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "usertrust.com"
  - 0 issuewild "certainly.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: isc.org
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May 11 06:23:05 2027 GMT
  host: www.isc.org
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    alpn:
    - h3
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 06:07:59 2027 GMT
  host: kb.isc.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kea DHCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kea DHCP, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kea DHCP
provider_slug: kea
slug: kea-domain-security
source_filename: kea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.isc.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 06:23:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: kb.isc.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:07:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: isc.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"usertrust.com\"\n  - 0 issuewild \"certainly.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n\
  \  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kea/security/kea-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DHCP
- Open Source
- Server Software
- REST API
- Database Backend
- Technical Support
---
