---
api_specs:
- filename: golinks-openapi-generated.yml
  format: yaml
  label: GoLinks API
  slug: golinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golinks/openapi/_ae-authored/golinks-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: golinks.io
  spf: true
hosts:
- cert_expires: Jun 10 17:46:02 2027 GMT
  host: www.golinks.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GoLinks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoLinks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GoLinks
provider_slug: golinks
slug: golinks-domain-security
source_filename: golinks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.golinks.io\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 10 17:46:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: golinks.io\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/golinks/security/golinks-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- URL Shorteners
- Knowledge Management
- Enterprise
- Artificial Intelligence
---
