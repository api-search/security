---
api_specs:
- filename: returnolio-com-openapi-generated.yml
  format: yaml
  label: Returnolio API
  slug: returnolio-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/returnolio-com/openapi/_ae-authored/returnolio-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: returnolio.com
  spf: true
hosts:
- cert_expires: Jan 13 13:06:03 2027 GMT
  host: returnolio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Returnolio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Returnolio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Returnolio
provider_slug: returnolio-com
slug: returnolio-com-domain-security
source_filename: returnolio-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: returnolio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 13:06:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: returnolio.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/returnolio-com/security/returnolio-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Stock Analysis
- Research
- Transparency
- Artificial Intelligence
---
