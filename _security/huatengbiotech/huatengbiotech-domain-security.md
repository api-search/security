---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: huatengbiotech.com
  spf: true
hosts:
- cert_expires: Mar  3 16:12:21 2027 GMT
  host: www.huatengbiotech.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Huatengbiotech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Huatengbiotech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Huatengbiotech
provider_slug: huatengbiotech
slug: huatengbiotech-domain-security
source_filename: huatengbiotech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.huatengbiotech.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 16:12:21 2027 GMT\n  hsts: false\ndomains:\n- domain: huatengbiotech.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/huatengbiotech/security/huatengbiotech-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- CRO
- Preclinical
- Biotechnology
- Animal Models
---
