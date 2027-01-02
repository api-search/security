---
description: ''
domains:
- caa:
  - 0 issue "globalsign.com"
  - 0 iodef "mailto:security@oatly.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: oatly.com
  spf: true
hosts:
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: www.oatly.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Oatly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oatly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Oatly
provider_slug: oatly
slug: oatly-domain-security
source_filename: oatly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.oatly.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: oatly.com\n  dnssec: true\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 iodef \"mailto:security@oatly.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oatly/security/oatly-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Sustainability
- Health
---
