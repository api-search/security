---
api_specs:
- filename: dad-jokes-integrations-api-openapi.yml
  format: yaml
  label: Dad Jokes (icanhazdadjoke) Integrations API
  slug: dad-jokes-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dad-jokes/openapi/dad-jokes-integrations-api-openapi.yml
- filename: dad-jokes-jokes-api-openapi.yml
  format: yaml
  label: Dad Jokes (icanhazdadjoke) Jokes API
  slug: dad-jokes-jokes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dad-jokes/openapi/dad-jokes-jokes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: icanhazdadjoke.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 23:29:33 2027 GMT
  host: icanhazdadjoke.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dad Jokes (icanhazdadjoke) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dad Jokes (icanhazdadjoke), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Dad Jokes (icanhazdadjoke)
provider_slug: dad-jokes
slug: dad-jokes-domain-security
source_filename: dad-jokes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: icanhazdadjoke.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:29:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: icanhazdadjoke.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dad-jokes/security/dad-jokes-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Dad Jokes
- Humor
- Comedy
- Random
- Jokes
- Slack
- Discord
---
