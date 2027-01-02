---
api_specs:
- filename: 4chan-archive-api-openapi.yml
  format: yaml
  label: 4chan Archive API
  slug: 4chan-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chan/openapi/4chan-archive-api-openapi.yml
- filename: 4chan-boards-api-openapi.yml
  format: yaml
  label: 4chan Boards API
  slug: 4chan-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chan/openapi/4chan-boards-api-openapi.yml
- filename: 4chan-catalog-api-openapi.yml
  format: yaml
  label: 4chan Catalog API
  slug: 4chan-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chan/openapi/4chan-catalog-api-openapi.yml
- filename: 4chan-indexes-api-openapi.yml
  format: yaml
  label: 4chan Indexes API
  slug: 4chan-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chan/openapi/4chan-indexes-api-openapi.yml
- filename: 4chan-threadlist-api-openapi.yml
  format: yaml
  label: 4chan Threadlist API
  slug: 4chan-threadlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chan/openapi/4chan-threadlist-api-openapi.yml
- filename: 4chan-threads-api-openapi.yml
  format: yaml
  label: 4chan Threads API
  slug: 4chan-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chan/openapi/4chan-threads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: 4chan.org
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 4cdn.org
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 00:04:26 2027 GMT
  host: www.4chan.org
  hsts: null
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
- cert_expires: Jan 31 07:04:18 2027 GMT
  host: a.4cdn.org
  hsts: null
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
name: 4chan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 4chan, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: 4chan
provider_slug: 4chan
slug: 4chan-domain-security
source_filename: 4chan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.4chan.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 00:04:26 2027 GMT\n  hsts: null\n- host: a.4cdn.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 07:04:18 2027 GMT\n  hsts: null\ndomains:\n- domain: 4chan.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: 4cdn.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/4chan/security/4chan-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Social
- Bulletin Board
- Imageboard
- Read Only
- JSON
- Public APIs
- Community
---
