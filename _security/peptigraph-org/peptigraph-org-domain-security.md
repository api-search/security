---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: true
  domain: peptigraph.org
  spf: true
hosts:
- cert_expires: Jan 22 07:03:03 2027 GMT
  host: peptigraph.org
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Peptigraph Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peptigraph, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Peptigraph
provider_slug: peptigraph-org
slug: peptigraph-org-domain-security
source_filename: peptigraph-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peptigraph.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 07:03:03 2027 GMT\n  hsts: null\ndomains:\n- domain: peptigraph.org\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peptigraph-org/security/peptigraph-org-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Peptides
- Market Data
- Price Comparison
- Lab Reports
- Community Feedback
- Grey-Market
---
