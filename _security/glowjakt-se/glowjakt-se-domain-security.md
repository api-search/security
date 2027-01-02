---
api_specs:
- filename: glowjakt-se-attributes-api-openapi.yml
  format: yaml
  label: Glowjakt Attributes API
  slug: glowjakt-se-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-attributes-api-openapi.yml
- filename: glowjakt-se-brands-api-openapi.yml
  format: yaml
  label: Glowjakt Brands API
  slug: glowjakt-se-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-brands-api-openapi.yml
- filename: glowjakt-se-categories-api-openapi.yml
  format: yaml
  label: Glowjakt Categories API
  slug: glowjakt-se-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-categories-api-openapi.yml
- filename: glowjakt-se-guides-api-openapi.yml
  format: yaml
  label: Glowjakt Guides API
  slug: glowjakt-se-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-guides-api-openapi.yml
- filename: glowjakt-se-ingredients-api-openapi.yml
  format: yaml
  label: Glowjakt Ingredients API
  slug: glowjakt-se-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-ingredients-api-openapi.yml
- filename: glowjakt-se-products-api-openapi.yml
  format: yaml
  label: Glowjakt Products API
  slug: glowjakt-se-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-products-api-openapi.yml
- filename: glowjakt-se-stats-api-openapi.yml
  format: yaml
  label: Glowjakt Stats API
  slug: glowjakt-se-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-stats-api-openapi.yml
- filename: glowjakt-se-themes-api-openapi.yml
  format: yaml
  label: Glowjakt Themes API
  slug: glowjakt-se-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-themes-api-openapi.yml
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
  domain: glowjakt.se
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: glowjakt.no
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 21:06:51 2027 GMT
  host: glowjakt.se
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 21 21:06:51 2027 GMT
  host: api.glowjakt.se
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 12:06:57 2027 GMT
  host: api.glowjakt.no
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Glowjakt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glowjakt, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Glowjakt
provider_slug: glowjakt-se
slug: glowjakt-se-domain-security
source_filename: glowjakt-se-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glowjakt.se\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:06:51 2027 GMT\n  hsts: null\n- host: api.glowjakt.se\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:06:51 2027 GMT\n  hsts: null\n- host: api.glowjakt.no\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:06:57 2027 GMT\n  hsts: null\ndomains:\n- domain: glowjakt.se\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: glowjakt.no\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glowjakt-se/security/glowjakt-se-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Makeup
- Hair Care
- Beauty
- Cosmetics
---
