---
api_specs:
- filename: lionrapid-com-openapi-generated.yml
  format: yaml
  label: Lionrapid API
  slug: lionrapid-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lionrapid-com/openapi/_ae-authored/lionrapid-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: lionrapid.com
  spf: true
hosts:
- cert_expires: Feb 16 07:03:17 2027 GMT
  host: www.lionrapid.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lionrapid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lionrapid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lionrapid
provider_slug: lionrapid-com
slug: lionrapid-com-domain-security
source_filename: lionrapid-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lionrapid.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 07:03:17 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: lionrapid.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lionrapid-com/security/lionrapid-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Translation
- Localization
- Software-as-a-Service
- EU-hosted
---
