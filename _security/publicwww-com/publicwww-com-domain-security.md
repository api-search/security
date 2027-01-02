---
api_specs:
- filename: publicwww-com-account-api-openapi.yml
  format: yaml
  label: PublicWWW Account API
  slug: publicwww-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicwww-com/openapi/publicwww-com-account-api-openapi.yml
- filename: publicwww-com-clusters-api-openapi.yml
  format: yaml
  label: PublicWWW Clusters API
  slug: publicwww-com-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicwww-com/openapi/publicwww-com-clusters-api-openapi.yml
- filename: publicwww-com-search-api-openapi.yml
  format: yaml
  label: PublicWWW Search API
  slug: publicwww-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicwww-com/openapi/publicwww-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: publicwww.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 15:34:18 2027 GMT
  host: publicwww.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 15:34:18 2027 GMT
  host: api.publicwww.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PublicWWW Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PublicWWW, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PublicWWW
provider_slug: publicwww-com
slug: publicwww-com-domain-security
source_filename: publicwww-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: publicwww.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:34:18 2027 GMT\n  hsts: false\n- host: api.publicwww.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:34:18 2027 GMT\n  hsts: false\ndomains:\n- domain: publicwww.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/publicwww-com/security/publicwww-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Source Code Search
- Web Search Engine
- Digital Marketing Research
- Affiliate Marketing
- AI Assistant
---
