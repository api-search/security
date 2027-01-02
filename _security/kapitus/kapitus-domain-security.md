---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "securetrust.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: kapitus.com
  spf: true
hosts:
- cert_expires: Jan 16 05:35:03 2027 GMT
  host: kapitus.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kapitus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kapitus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kapitus
provider_slug: kapitus
slug: kapitus-domain-security
source_filename: kapitus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kapitus.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 05:35:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kapitus.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"securetrust.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kapitus/security/kapitus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Small Business
- Loans
- Credit
- Funding
---
