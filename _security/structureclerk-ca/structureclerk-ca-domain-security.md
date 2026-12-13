---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: structureclerk.ca
  spf: true
hosts:
- cert_expires: Jan 25 08:19:12 2027 GMT
  host: structureclerk.ca
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: structureclerk-ca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for structureclerk-ca, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: structureclerk-ca
provider_slug: structureclerk-ca
slug: structureclerk-ca-domain-security
source_filename: structureclerk-ca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: structureclerk.ca\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:19:12 2027 GMT\n  hsts: null\ndomains:\n- domain: structureclerk.ca\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/structureclerk-ca/security/structureclerk-ca-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
