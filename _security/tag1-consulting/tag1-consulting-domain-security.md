---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: tag1consulting.com
  spf: true
hosts:
- cert_expires: Dec 30 07:57:09 2026 GMT
  host: tag1consulting.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tag1 Consulting Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tag1 Consulting, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tag1 Consulting
provider_slug: tag1-consulting
slug: tag1-consulting-domain-security
source_filename: tag1-consulting-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tag1consulting.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 07:57:09 2026 GMT\n  hsts: null\ndomains:\n- domain: tag1consulting.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tag1-consulting/security/tag1-consulting-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Consulting
- Drupal
- Open Source
- Performance
- DevOps
- WordPress
---
