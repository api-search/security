---
api_specs:
- filename: iajus-com-br-decision-api-openapi.yml
  format: yaml
  label: IAJUS Direito Brasileiro Decision API
  slug: iajus-com-br-decision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iajus-com-br/openapi/iajus-com-br-decision-api-openapi.yml
- filename: iajus-com-br-legislacao-api-openapi.yml
  format: yaml
  label: IAJUS Direito Brasileiro Legislacao API
  slug: iajus-com-br-legislacao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iajus-com-br/openapi/iajus-com-br-legislacao-api-openapi.yml
- filename: iajus-com-br-search-api-openapi.yml
  format: yaml
  label: IAJUS Direito Brasileiro Search API
  slug: iajus-com-br-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iajus-com-br/openapi/iajus-com-br-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: iajus.com.br
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 10 06:52:32 2027 GMT
  host: iajus.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IAJUS Direito Brasileiro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IAJUS Direito Brasileiro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: IAJUS Direito Brasileiro
provider_slug: iajus-com-br
slug: iajus-com-br-domain-security
source_filename: iajus-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: iajus.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:52:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: iajus.com.br\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iajus-com-br/security/iajus-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- LegalTech
- AI
- Brazil
- Law
---
