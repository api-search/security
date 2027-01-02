---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: smartertechnologies.com
  spf: true
hosts:
- cert_expires: Mar  7 00:51:45 2027 GMT
  host: smartertechnologies.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Smarter Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smarter Technologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Smarter Technologies
provider_slug: smartertechnologies
slug: smartertechnologies-domain-security
source_filename: smartertechnologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartertechnologies.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:51:45 2027 GMT\n  hsts: false\ndomains:\n- domain: smartertechnologies.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartertechnologies/security/smartertechnologies-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- IoT
- Digital Services
- Device Management
- Data Analytics
---
