---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: atlasconsolidated.com
  spf: true
hosts:
- cert_expires: Jun  3 15:56:02 2027 GMT
  host: www.atlasconsolidated.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Atlas Consolidated Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atlas Consolidated, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Atlas Consolidated
provider_slug: atlasconsolidated-com
slug: atlasconsolidated-com-domain-security
source_filename: atlasconsolidated-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.atlasconsolidated.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 15:56:02 2027 GMT\n  hsts: false\ndomains:\n- domain: atlasconsolidated.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atlasconsolidated-com/security/atlasconsolidated-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Fintech
- Banking as a Service
- Digital Banking
- Core Banking
- Financial Inclusion
- Savings
- Singapore
---
