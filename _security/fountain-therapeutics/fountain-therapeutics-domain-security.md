---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: fountainml.com
  spf: false
hosts:
- cert_expires: Feb  4 15:21:46 2027 GMT
  host: www.fountainml.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fountain Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fountain Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Fountain Therapeutics
provider_slug: fountain-therapeutics
slug: fountain-therapeutics-domain-security
source_filename: fountain-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fountainml.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 15:21:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: fountainml.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fountain-therapeutics/security/fountain-therapeutics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Biotechnology
- Therapeutics
- Aging
- Skin
- Muscle
---
