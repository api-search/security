---
api_specs:
- filename: taylor-morrison-home-communities-api-openapi.yml
  format: yaml
  label: taylor-morrison-home Communities API
  slug: taylor-morrison-home-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taylor-morrison-home/openapi/taylor-morrison-home-communities-api-openapi.yml
- filename: taylor-morrison-home-design-api-openapi.yml
  format: yaml
  label: taylor-morrison-home Design API
  slug: taylor-morrison-home-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taylor-morrison-home/openapi/taylor-morrison-home-design-api-openapi.yml
- filename: taylor-morrison-home-floor-plans-api-openapi.yml
  format: yaml
  label: taylor-morrison-home Floor Plans API
  slug: taylor-morrison-home-floor-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taylor-morrison-home/openapi/taylor-morrison-home-floor-plans-api-openapi.yml
- filename: taylor-morrison-home-homes-api-openapi.yml
  format: yaml
  label: taylor-morrison-home Homes API
  slug: taylor-morrison-home-homes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taylor-morrison-home/openapi/taylor-morrison-home-homes-api-openapi.yml
- filename: taylor-morrison-home-lots-api-openapi.yml
  format: yaml
  label: taylor-morrison-home Lots API
  slug: taylor-morrison-home-lots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taylor-morrison-home/openapi/taylor-morrison-home-lots-api-openapi.yml
- filename: taylor-morrison-home-reservations-api-openapi.yml
  format: yaml
  label: taylor-morrison-home Reservations API
  slug: taylor-morrison-home-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taylor-morrison-home/openapi/taylor-morrison-home-reservations-api-openapi.yml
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
  domain: taylormorrison.com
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
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: taylormorrisonfunding.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 04:18:20 2027 GMT
  host: www.taylormorrison.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: www.taylormorrisonfunding.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Taylor Morrison Home Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taylor Morrison Home, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Taylor Morrison Home
provider_slug: taylor-morrison-home
slug: taylor-morrison-home-domain-security
source_filename: taylor-morrison-home-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.taylormorrison.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 04:18:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.taylormorrisonfunding.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: taylormorrison.com\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: taylormorrisonfunding.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taylor-morrison-home/security/taylor-morrison-home-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Homebuilding
- Real Estate
- Fortune 1000
- New Homes
- Community
- Mortgage
---
