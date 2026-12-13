---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: evpassport.com
  spf: true
hosts:
- cert_expires: Jan  5 19:36:52 2027 GMT
  host: evpassport.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EVPassport – Enterprise EV Charging Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EVPassport – Enterprise EV Charging Solutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: EVPassport – Enterprise EV Charging Solutions
provider_slug: evpassport
slug: evpassport-domain-security
source_filename: evpassport-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: evpassport.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 19:36:52 2027 GMT\n  hsts: false\ndomains:\n- domain: evpassport.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evpassport/security/evpassport-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- EV Charging
- Enterprise
- Infrastructure
- North America
- Software-as-a-Service
---
