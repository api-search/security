---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: xrechnung-pro.de
  spf: true
hosts:
- host: xrechnung-pro.de
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: XRechnung Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XRechnung Pro, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: XRechnung Pro
provider_slug: xrechnung-pro-de
slug: xrechnung-pro-de-domain-security
source_filename: xrechnung-pro-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xrechnung-pro.de\n  https: false\ndomains:\n- domain: xrechnung-pro.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xrechnung-pro-de/security/xrechnung-pro-de-domain-security.yml
summary_line: DMARC
tags:
- Company
---
