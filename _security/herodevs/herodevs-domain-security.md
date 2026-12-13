---
api_specs:
- filename: herodevs-openapi-generated.yml
  format: yaml
  label: HeroDevs API
  slug: herodevs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herodevs/openapi/_ae-authored/herodevs-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: herodevs.com
  spf: true
hosts:
- cert_expires: Feb 10 18:00:37 2027 GMT
  host: www.herodevs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HeroDevs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HeroDevs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HeroDevs
provider_slug: herodevs
slug: herodevs-domain-security
source_filename: herodevs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.herodevs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:00:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: herodevs.com\n  dnssec: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/herodevs/security/herodevs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Open Source
- Legacy Support
- Enterprise
- Compliance
---
