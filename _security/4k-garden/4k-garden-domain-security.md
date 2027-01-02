---
api_specs:
- filename: 4k-garden-auth-controller-api-openapi.yml
  format: yaml
  label: 4K Garden Auth Controller API
  slug: 4k-garden-auth-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4k-garden/openapi/4k-garden-auth-controller-api-openapi.yml
- filename: 4k-garden-customer-controller-api-openapi.yml
  format: yaml
  label: 4K Garden Customer Controller API
  slug: 4k-garden-customer-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4k-garden/openapi/4k-garden-customer-controller-api-openapi.yml
- filename: 4k-garden-enterprise-controller-api-openapi.yml
  format: yaml
  label: 4K Garden Enterprise Controller API
  slug: 4k-garden-enterprise-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4k-garden/openapi/4k-garden-enterprise-controller-api-openapi.yml
- filename: 4k-garden-frontend-controller-api-openapi.yml
  format: yaml
  label: 4K Garden Frontend Controller API
  slug: 4k-garden-frontend-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4k-garden/openapi/4k-garden-frontend-controller-api-openapi.yml
- filename: 4k-garden-tvc-controller-api-openapi.yml
  format: yaml
  label: 4K Garden Tvc Controller API
  slug: 4k-garden-tvc-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4k-garden/openapi/4k-garden-tvc-controller-api-openapi.yml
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
  domain: 4kgarden.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fly4k.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.4kgarden.com
  https: false
  https_record:
    present: false
- cert_expires: May  7 23:59:59 2027 GMT
  host: www.fly4k.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May  7 23:59:59 2027 GMT
  host: video-cn.fly4k.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 4K Garden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 4K Garden, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 4K Garden
provider_slug: 4k-garden
slug: 4k-garden-domain-security
source_filename: 4k-garden-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.4kgarden.com\n  https_record:\n    present: false\n  https: false\n- host: www.fly4k.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: false\n- host: video-cn.fly4k.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: 4kgarden.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fly4k.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/4k-garden/security/4k-garden-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Video
- Ultra High Definition
- Media and Entertainment
- Content Distribution
- Live Streaming
- Artificial Intelligence
- Video Super Resolution
- Virtual Reality
- China
---
