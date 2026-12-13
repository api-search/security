---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: irt-systemx.fr
  spf: true
hosts:
- cert_expires: Jan 21 19:47:04 2027 GMT
  host: irt-systemx.fr
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IRT SystemX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IRT SystemX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: IRT SystemX
provider_slug: irt-systemx
slug: irt-systemx-domain-security
source_filename: irt-systemx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: irt-systemx.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 19:47:04 2027 GMT\n  hsts: false\ndomains:\n- domain: irt-systemx.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/irt-systemx/security/irt-systemx-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Research
- Artificial Intelligence
- Digital Twin
- Open Source
- France
---
