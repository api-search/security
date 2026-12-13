---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: consigliera.com
  spf: false
hosts:
- cert_expires: Dec 28 15:45:14 2026 GMT
  host: www.consigliera.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Consigliera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Consigliera, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Consigliera
provider_slug: consigliera
slug: consigliera-domain-security
source_filename: consigliera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.consigliera.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 15:45:14 2026 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: consigliera.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/consigliera/security/consigliera-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
