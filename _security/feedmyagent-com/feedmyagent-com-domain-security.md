---
api_specs:
- filename: feedmyagent-com-briefs-api-openapi.yml
  format: yaml
  label: FeedMyAgent Briefs API
  slug: feedmyagent-com-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-briefs-api-openapi.yml
- filename: feedmyagent-com-feed-xml-api-openapi.yml
  format: yaml
  label: FeedMyAgent Feed.xml API
  slug: feedmyagent-com-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-feed-xml-api-openapi.yml
- filename: feedmyagent-com-items-api-openapi.yml
  format: yaml
  label: FeedMyAgent Items API
  slug: feedmyagent-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-items-api-openapi.yml
- filename: feedmyagent-com-keys-api-openapi.yml
  format: yaml
  label: FeedMyAgent Keys API
  slug: feedmyagent-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-keys-api-openapi.yml
- filename: feedmyagent-com-products-api-openapi.yml
  format: yaml
  label: FeedMyAgent Products API
  slug: feedmyagent-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-products-api-openapi.yml
- filename: feedmyagent-com-stats-api-openapi.yml
  format: yaml
  label: FeedMyAgent Stats API
  slug: feedmyagent-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-stats-api-openapi.yml
- filename: feedmyagent-com-tags-api-openapi.yml
  format: yaml
  label: FeedMyAgent Tags API
  slug: feedmyagent-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedmyagent-com/openapi/feedmyagent-com-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: feedmyagent.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 07:52:36 2027 GMT
  host: feedmyagent.com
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
- cert_expires: Mar  1 19:52:13 2027 GMT
  host: api.feedmyagent.com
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
name: FeedMyAgent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FeedMyAgent, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FeedMyAgent
provider_slug: feedmyagent-com
slug: feedmyagent-com-domain-security
source_filename: feedmyagent-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: feedmyagent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 07:52:36 2027 GMT\n  hsts: false\n- host: api.feedmyagent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:52:13 2027 GMT\n  hsts: null\ndomains:\n- domain: feedmyagent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feedmyagent-com/security/feedmyagent-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Technology
- News
- Security
- Compliance
- Data Feed
---
