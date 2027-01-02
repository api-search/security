---
api_specs:
- filename: jelly-belly-beans-api-openapi.yml
  format: yaml
  label: Jelly Belly Beans API
  slug: jelly-belly-beans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jelly-belly/openapi/jelly-belly-beans-api-openapi.yml
- filename: jelly-belly-combinations-api-openapi.yml
  format: yaml
  label: Jelly Belly Combinations API
  slug: jelly-belly-combinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jelly-belly/openapi/jelly-belly-combinations-api-openapi.yml
- filename: jelly-belly-facts-api-openapi.yml
  format: yaml
  label: Jelly Belly Facts API
  slug: jelly-belly-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jelly-belly/openapi/jelly-belly-facts-api-openapi.yml
- filename: jelly-belly-milestones-api-openapi.yml
  format: yaml
  label: Jelly Belly MileStones API
  slug: jelly-belly-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jelly-belly/openapi/jelly-belly-milestones-api-openapi.yml
- filename: jelly-belly-recipes-api-openapi.yml
  format: yaml
  label: Jelly Belly Recipes API
  slug: jelly-belly-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jelly-belly/openapi/jelly-belly-recipes-api-openapi.yml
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
  domain: jellybelly.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
- bimi: false
  caa:
  - 128 issue "amazon.com"
  - 128 iodef "mailto:security@netlify.com"
  - 128 issue "digicert.com;account=2d83e9ac9b6776c3f215150f6ebceea8cefe3bc2e1fb5efffb1d71e200575226"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: netlify.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 15:32:43 2027 GMT
  host: www.jellybelly.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: jelly-belly-wiki.netlify.app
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
- cert_expires: Feb 17 22:53:10 2027 GMT
  host: jellybellywikiapi.onrender.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jelly Belly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jelly Belly, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Jelly Belly
provider_slug: jelly-belly
slug: jelly-belly-domain-security
source_filename: jelly-belly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jellybelly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:32:43 2027 GMT\n  hsts: false\n- host: jelly-belly-wiki.netlify.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: jellybellywikiapi.onrender.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:53:10 2027 GMT\n  hsts: null\ndomains:\n- domain: jellybelly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: netlify.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"amazon.com\"\n  - 128 iodef \"mailto:security@netlify.com\"\n  - 128 issue \"digicert.com;account=2d83e9ac9b6776c3f215150f6ebceea8cefe3bc2e1fb5efffb1d71e200575226\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jelly-belly/security/jelly-belly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Beans
- Candy
- Confectionery
- Food
- Jelly Beans
- Recipes
---
