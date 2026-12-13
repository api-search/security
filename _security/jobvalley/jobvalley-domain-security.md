---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: jobvalley.com
  spf: true
hosts:
- cert_expires: Feb 17 04:00:43 2027 GMT
  host: jobvalley.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jobvalley Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jobvalley, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Jobvalley
provider_slug: jobvalley
slug: jobvalley-domain-security
source_filename: jobvalley-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jobvalley.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 04:00:43 2027 GMT\n  hsts: null\ndomains:\n- domain: jobvalley.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jobvalley/security/jobvalley-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Staffing
- Human Resources
- Flexible Work
- Student Jobs
- Germany
---
