---
api_specs:
- filename: mojang-attributes-api-openapi.yml
  format: yaml
  label: Mojang Attributes API
  slug: mojang-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-attributes-api-openapi.yml
- filename: mojang-authentication-api-openapi.yml
  format: yaml
  label: Mojang Authentication API
  slug: mojang-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-authentication-api-openapi.yml
- filename: mojang-blocklist-api-openapi.yml
  format: yaml
  label: Mojang Blocklist API
  slug: mojang-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-blocklist-api-openapi.yml
- filename: mojang-capes-api-openapi.yml
  format: yaml
  label: Mojang Capes API
  slug: mojang-capes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-capes-api-openapi.yml
- filename: mojang-entitlements-api-openapi.yml
  format: yaml
  label: Mojang Entitlements API
  slug: mojang-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-entitlements-api-openapi.yml
- filename: mojang-friends-api-openapi.yml
  format: yaml
  label: Mojang Friends API
  slug: mojang-friends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-friends-api-openapi.yml
- filename: mojang-keys-api-openapi.yml
  format: yaml
  label: Mojang Keys API
  slug: mojang-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-keys-api-openapi.yml
- filename: mojang-presence-api-openapi.yml
  format: yaml
  label: Mojang Presence API
  slug: mojang-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-presence-api-openapi.yml
- filename: mojang-server-api-openapi.yml
  format: yaml
  label: Mojang Server API
  slug: mojang-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-server-api-openapi.yml
- filename: mojang-session-api-openapi.yml
  format: yaml
  label: Mojang Session API
  slug: mojang-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-session-api-openapi.yml
- filename: mojang-skins-api-openapi.yml
  format: yaml
  label: Mojang Skins API
  slug: mojang-skins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-skins-api-openapi.yml
- filename: mojang-textures-api-openapi.yml
  format: yaml
  label: Mojang Textures API
  slug: mojang-textures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-textures-api-openapi.yml
- filename: mojang-identity-api-openapi.yml
  format: yaml
  label: Mojang Identity API
  slug: mojang-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-identity-api-openapi.yml
- filename: mojang-profile-api-openapi.yml
  format: yaml
  label: Mojang Profile API
  slug: mojang-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mojang/openapi/mojang-profile-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:caarecordaware@microsoft.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "microsoft.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: minecraft.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: minecraft.wiki
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 24 21:20:54 2027 GMT
  host: www.minecraft.net
  hsts: true
  hsts_max_age: 7884000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 08:46:16 2027 GMT
  host: minecraft.wiki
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
- cert_expires: Mar  8 16:38:12 2027 GMT
  host: api.minecraftservices.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mojang Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mojang, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mojang
provider_slug: mojang
slug: mojang-domain-security
source_filename: mojang-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.minecraft.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 21:20:54 2027 GMT\n  hsts: true\n  hsts_max_age: 7884000\n- host: minecraft.wiki\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 08:46:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.minecraftservices.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 16:38:12 2027 GMT\n  hsts: null\ndomains:\n- domain: minecraft.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:caarecordaware@microsoft.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"microsoft.com\"\n \
  \ - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: minecraft.wiki\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mojang/security/mojang-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Minecraft
- Gaming
- Identity
- Player Profiles
- Sessions
- Public APIs
- Video Games
---
