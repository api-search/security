---
api_specs:
- filename: battle-net-card-backs-api-openapi.yml
  format: yaml
  label: Battle.net Card Backs API
  slug: battle-net-card-backs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/battle-net/openapi/battle-net-card-backs-api-openapi.yml
- filename: battle-net-cards-api-openapi.yml
  format: yaml
  label: Battle.net Cards API
  slug: battle-net-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/battle-net/openapi/battle-net-cards-api-openapi.yml
- filename: battle-net-decks-api-openapi.yml
  format: yaml
  label: Battle.net Decks API
  slug: battle-net-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/battle-net/openapi/battle-net-decks-api-openapi.yml
- filename: battle-net-metadata-api-openapi.yml
  format: yaml
  label: Battle.net Metadata API
  slug: battle-net-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/battle-net/openapi/battle-net-metadata-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: battle.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blizzard.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: battle.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: community.developer.battle.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun  2 00:24:01 2027 GMT
  host: us.api.blizzard.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Battle.net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Battle.net, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Battle.net
provider_slug: battle-net
slug: battle-net-domain-security
source_filename: battle-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: battle.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: community.developer.battle.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: us.api.blizzard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  2 00:24:01 2027 GMT\n  hsts: null\ndomains:\n- domain: battle.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ blizzard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/battle-net/security/battle-net-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Games
- Gaming
- Blizzard
- World Of Warcraft
- Diablo
- Hearthstone
- Starcraft
---
