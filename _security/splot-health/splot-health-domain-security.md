---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: splot.health
  spf: true
hosts:
- cert_expires: Feb  4 17:31:28 2027 GMT
  host: splot.health
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Splot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Splot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Splot
provider_slug: splot-health
slug: splot-health-domain-security
source_filename: splot-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: splot.health\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:31:28 2027 GMT\n  hsts: false\ndomains:\n- domain: splot.health\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/splot-health/security/splot-health-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Health
- Fitness
- Nutrition
- Tracking
- Wellness
---
