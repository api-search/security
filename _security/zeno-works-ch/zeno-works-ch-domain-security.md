---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: zeno-works.ch
  spf: true
hosts:
- cert_expires: Dec 27 15:54:58 2026 GMT
  host: zeno-works.ch
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zeno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zeno, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Zeno
provider_slug: zeno-works-ch
slug: zeno-works-ch-domain-security
source_filename: zeno-works-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zeno-works.ch\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 15:54:58 2026 GMT\n  hsts: false\ndomains:\n- domain: zeno-works.ch\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeno-works-ch/security/zeno-works-ch-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Accounting
- Artificial Intelligence
- Swiss
- Bookkeeping
- Small Business
---
