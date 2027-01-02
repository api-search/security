---
description: ''
domains:
- caa:
  - cdn.webflow.com.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: capix.ai
  spf: true
hosts:
- cert_expires: Jan 29 13:43:32 2027 GMT
  host: capix.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Capix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Capix
provider_slug: capix
slug: capix-domain-security
source_filename: capix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: capix.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:43:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: capix.ai\n  dnssec: true\n  caa:\n  - cdn.webflow.com.\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capix/security/capix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Private Equity
- Deal Sourcing
- Company Data
- Investment Banking
- Market Intelligence
---
