---
api_specs:
- filename: printfriendly-com-convert-api-openapi.yml
  format: yaml
  label: PrintFriendly Convert API
  slug: printfriendly-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printfriendly-com/openapi/printfriendly-com-convert-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: printfriendly.com
  spf: true
hosts:
- cert_expires: Feb 10 21:31:37 2027 GMT
  host: printfriendly.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PrintFriendly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PrintFriendly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PrintFriendly
provider_slug: printfriendly-com
slug: printfriendly-com-domain-security
source_filename: printfriendly-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: printfriendly.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:31:37 2027 GMT\n  hsts: null\ndomains:\n- domain: printfriendly.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/printfriendly-com/security/printfriendly-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Print Friendly
- PDF
- Advertising Removal
- Productivity
---
