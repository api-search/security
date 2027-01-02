---
description: ''
domains:
- caa:
  - 0 iodef "mailto:caa@automattic.com"
  - 0 issue "letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/36334489"
  - 0 issuewild "letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/36334489"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: wordpress.com
  spf: true
hosts:
- cert_expires: Mar 10 17:11:12 2027 GMT
  host: wordpress.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 10 17:11:12 2027 GMT
  host: developer.wordpress.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WordPress.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WordPress.com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WordPress.com
provider_slug: wordpresscom
slug: wordpresscom-domain-security
source_filename: wordpresscom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wordpress.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:11:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.wordpress.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:11:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wordpress.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:caa@automattic.com\"\n  - 0 issue \"letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/36334489\"\n  - 0 issuewild \"letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/36334489\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wordpresscom/security/wordpresscom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Website Builder
- Managed Hosting
- Professional Email
- E-Commerce
- AI Tools
- Plugins
---
