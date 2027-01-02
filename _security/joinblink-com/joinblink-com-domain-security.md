---
api_specs:
- filename: joinblink-com-access-api-openapi.yml
  format: yaml
  label: Blink Access API
  slug: joinblink-com-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-access-api-openapi.yml
- filename: joinblink-com-chats-api-openapi.yml
  format: yaml
  label: Blink Chats API
  slug: joinblink-com-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-chats-api-openapi.yml
- filename: joinblink-com-feed-api-openapi.yml
  format: yaml
  label: Blink Feed API
  slug: joinblink-com-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-feed-api-openapi.yml
- filename: joinblink-com-forms-api-openapi.yml
  format: yaml
  label: Blink Forms API
  slug: joinblink-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-forms-api-openapi.yml
- filename: joinblink-com-group-api-openapi.yml
  format: yaml
  label: Blink Group API
  slug: joinblink-com-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-group-api-openapi.yml
- filename: joinblink-com-linked-account-api-openapi.yml
  format: yaml
  label: Blink Linked Account API
  slug: joinblink-com-linked-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-linked-account-api-openapi.yml
- filename: joinblink-com-linked-accounts-api-openapi.yml
  format: yaml
  label: Blink Linked Accounts API
  slug: joinblink-com-linked-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-linked-accounts-api-openapi.yml
- filename: joinblink-com-members-api-openapi.yml
  format: yaml
  label: Blink Members API
  slug: joinblink-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-members-api-openapi.yml
- filename: joinblink-com-messages-api-openapi.yml
  format: yaml
  label: Blink Messages API
  slug: joinblink-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-messages-api-openapi.yml
- filename: joinblink-com-user-api-openapi.yml
  format: yaml
  label: Blink User API
  slug: joinblink-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-user-api-openapi.yml
- filename: joinblink-com-service-provider-config-api-openapi.yml
  format: yaml
  label: Blink Service Provider Config API
  slug: joinblink-com-service-provider-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinblink-com/openapi/joinblink-com-service-provider-config-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: joinblink.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 22:01:53 2027 GMT
  host: www.joinblink.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 22:25:59 2027 GMT
  host: developer.joinblink.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.joinblink.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blink, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Blink
provider_slug: joinblink-com
slug: joinblink-com-domain-security
source_filename: joinblink-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.joinblink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:01:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.joinblink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:25:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.joinblink.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: joinblink.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n\
  \  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/joinblink-com/security/joinblink-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Employee Experience
- Mobile First
- Frontline Workers
- Communications
---
