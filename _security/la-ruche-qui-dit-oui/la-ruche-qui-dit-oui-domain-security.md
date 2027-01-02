---
api_specs:
- filename: la-ruche-qui-dit-oui-assemblies-api-openapi.yml
  format: yaml
  label: La Ruche qui dit Oui! Assemblies API
  slug: la-ruche-qui-dit-oui-assemblies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-ruche-qui-dit-oui/openapi/la-ruche-qui-dit-oui-assemblies-api-openapi.yml
- filename: la-ruche-qui-dit-oui-authentication-api-openapi.yml
  format: yaml
  label: La Ruche qui dit Oui! Authentication API
  slug: la-ruche-qui-dit-oui-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-ruche-qui-dit-oui/openapi/la-ruche-qui-dit-oui-authentication-api-openapi.yml
- filename: la-ruche-qui-dit-oui-orders-api-openapi.yml
  format: yaml
  label: La Ruche qui dit Oui! Orders API
  slug: la-ruche-qui-dit-oui-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-ruche-qui-dit-oui/openapi/la-ruche-qui-dit-oui-orders-api-openapi.yml
- filename: la-ruche-qui-dit-oui-sale-api-openapi.yml
  format: yaml
  label: La Ruche qui dit Oui! Sale API
  slug: la-ruche-qui-dit-oui-sale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-ruche-qui-dit-oui/openapi/la-ruche-qui-dit-oui-sale-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: laruchequiditoui.fr
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thefoodassembly.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: laruchequiditoui.fr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: api.thefoodassembly.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: La Ruche qui dit Oui! Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for La Ruche qui dit Oui!, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: La Ruche qui dit Oui!
provider_slug: la-ruche-qui-dit-oui
slug: la-ruche-qui-dit-oui-domain-security
source_filename: la-ruche-qui-dit-oui-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: laruchequiditoui.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: null\n- host: api.thefoodassembly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: laruchequiditoui.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: thefoodassembly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/la-ruche-qui-dit-oui/security/la-ruche-qui-dit-oui-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Food
- Agriculture
- Marketplace
- E-Commerce
- Local Food
- Sustainability
- France
---
