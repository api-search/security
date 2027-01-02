---
api_specs:
- filename: nowyourlink-com-affiliate-api-openapi.yml
  format: yaml
  label: nowyourlink-com Affiliate API
  slug: nowyourlink-com-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowyourlink-com/openapi/nowyourlink-com-affiliate-api-openapi.yml
- filename: nowyourlink-com-agent-api-openapi.yml
  format: yaml
  label: nowyourlink-com Agent API
  slug: nowyourlink-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowyourlink-com/openapi/nowyourlink-com-agent-api-openapi.yml
- filename: nowyourlink-com-ask-api-openapi.yml
  format: yaml
  label: nowyourlink-com Ask API
  slug: nowyourlink-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowyourlink-com/openapi/nowyourlink-com-ask-api-openapi.yml
- filename: nowyourlink-com-checkout-sessions-api-openapi.yml
  format: yaml
  label: nowyourlink-com Checkout Sessions API
  slug: nowyourlink-com-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowyourlink-com/openapi/nowyourlink-com-checkout-sessions-api-openapi.yml
- filename: nowyourlink-com-sandbox-api-openapi.yml
  format: yaml
  label: nowyourlink-com Sandbox API
  slug: nowyourlink-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowyourlink-com/openapi/nowyourlink-com-sandbox-api-openapi.yml
- filename: nowyourlink-com-spotlight-api-openapi.yml
  format: yaml
  label: nowyourlink-com Spotlight API
  slug: nowyourlink-com-spotlight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowyourlink-com/openapi/nowyourlink-com-spotlight-api-openapi.yml
- filename: nowyourlink-com-spotlights-api-openapi.yml
  format: yaml
  label: nowyourlink-com Spotlights API
  slug: nowyourlink-com-spotlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowyourlink-com/openapi/nowyourlink-com-spotlights-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nowyourlink.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 22:03:46 2027 GMT
  host: nowyourlink.com
  hsts: false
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
- cert_expires: Feb 10 21:45:45 2027 GMT
  host: preview.nowyourlink.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: nowyourlink-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for nowyourlink-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: nowyourlink-com
provider_slug: nowyourlink-com
slug: nowyourlink-com-domain-security
source_filename: nowyourlink-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nowyourlink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:03:46 2027 GMT\n  hsts: false\n- host: preview.nowyourlink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:45:45 2027 GMT\n  hsts: false\ndomains:\n- domain: nowyourlink.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nowyourlink-com/security/nowyourlink-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Advertising
- Marketplace
- Auctions
- Technology
---
