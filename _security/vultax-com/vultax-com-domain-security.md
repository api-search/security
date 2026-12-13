---
api_specs:
- filename: vultax-com-iq-api-openapi.yml
  format: yaml
  label: Vultax Research Iq API
  slug: vultax-com-iq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vultax-com/openapi/vultax-com-iq-api-openapi.yml
- filename: vultax-com-metadata-api-openapi.yml
  format: yaml
  label: Vultax Research Metadata API
  slug: vultax-com-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vultax-com/openapi/vultax-com-metadata-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vultax.com
  spf: true
hosts:
- cert_expires: Feb 26 03:14:54 2027 GMT
  host: vultax.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vultax Research Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vultax Research, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vultax Research
provider_slug: vultax-com
slug: vultax-com-domain-security
source_filename: vultax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vultax.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 03:14:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vultax.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vultax-com/security/vultax-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Prediction Markets
- Crypto Research
- Regulatory Intelligence
- Market Analytics
- Data Archive
- Research Tools
---
