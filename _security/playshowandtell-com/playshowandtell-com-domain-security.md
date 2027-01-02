---
api_specs:
- filename: playshowandtell-com-challenge-api-openapi.yml
  format: yaml
  label: Show & Tell Challenge API
  slug: playshowandtell-com-challenge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-challenge-api-openapi.yml
- filename: playshowandtell-com-foul-api-openapi.yml
  format: yaml
  label: Show & Tell Foul API
  slug: playshowandtell-com-foul-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-foul-api-openapi.yml
- filename: playshowandtell-com-guess-api-openapi.yml
  format: yaml
  label: Show & Tell Guess API
  slug: playshowandtell-com-guess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-guess-api-openapi.yml
- filename: playshowandtell-com-lifeline-api-openapi.yml
  format: yaml
  label: Show & Tell Lifeline API
  slug: playshowandtell-com-lifeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-lifeline-api-openapi.yml
- filename: playshowandtell-com-start-api-openapi.yml
  format: yaml
  label: Show & Tell Start API
  slug: playshowandtell-com-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-start-api-openapi.yml
- filename: playshowandtell-com-status-api-openapi.yml
  format: yaml
  label: Show & Tell Status API
  slug: playshowandtell-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playshowandtell-com/openapi/playshowandtell-com-status-api-openapi.yml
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
  domain: playshowandtell.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 08:07:26 2027 GMT
  host: playshowandtell.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Show & Tell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Show & Tell, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Show & Tell
provider_slug: playshowandtell-com
slug: playshowandtell-com-domain-security
source_filename: playshowandtell-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: playshowandtell.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 08:07:26 2027 GMT\n  hsts: false\ndomains:\n- domain: playshowandtell.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playshowandtell-com/security/playshowandtell-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Photo Game
- AI Interaction
- Social Gaming
- Daily Challenges
- Community
---
