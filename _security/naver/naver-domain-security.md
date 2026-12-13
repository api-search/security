---
api_specs:
- filename: naver-clova-api-openapi.yml
  format: yaml
  label: Naver Clova API
  slug: naver-clova-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-clova-api-openapi.yml
- filename: naver-maps-api-openapi.yml
  format: yaml
  label: Naver Maps API
  slug: naver-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-maps-api-openapi.yml
- filename: naver-naver-login-api-openapi.yml
  format: yaml
  label: Naver Naver Login API
  slug: naver-naver-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-naver-login-api-openapi.yml
- filename: naver-naver-services-api-openapi.yml
  format: yaml
  label: Naver Naver Services API
  slug: naver-naver-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-naver-services-api-openapi.yml
- filename: naver-papago-api-openapi.yml
  format: yaml
  label: Naver Papago API
  slug: naver-papago-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-papago-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: navercorp.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: naver.com
  spf: true
hosts:
- cert_expires: Dec 19 23:59:59 2026 GMT
  host: www.navercorp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: developers.naver.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: openapi.naver.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Naver Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Naver, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Naver
provider_slug: naver
slug: naver-domain-security
source_filename: naver-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.navercorp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 19 23:59:59 2026 GMT\n  hsts: false\n- host: developers.naver.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: false\n- host: openapi.naver.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: navercorp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: naver.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/naver/security/naver-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Search
- Translation
- Maps
- Cloud Platform
- Artificial Intelligence
- South Korea
- OAuth
- SMS
- OCR
- Webtoon
- Authentication
---
