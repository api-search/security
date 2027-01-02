---
api_specs:
- filename: vng-realisatie-autorisaties-openapi.yml
  format: yaml
  label: VNG Realisatie Autorisaties API
  slug: vng-realisatie-autorisaties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vng-realisatie/openapi/vng-realisatie-autorisaties-openapi.yml
- filename: vng-realisatie-besluiten-openapi.yml
  format: yaml
  label: VNG Realisatie Besluiten API
  slug: vng-realisatie-besluiten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vng-realisatie/openapi/vng-realisatie-besluiten-openapi.yml
- filename: vng-realisatie-catalogi-openapi.yml
  format: yaml
  label: VNG Realisatie Catalogi API
  slug: vng-realisatie-catalogi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vng-realisatie/openapi/vng-realisatie-catalogi-openapi.yml
- filename: vng-realisatie-documenten-openapi.yml
  format: yaml
  label: VNG Realisatie Documenten API
  slug: vng-realisatie-documenten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vng-realisatie/openapi/vng-realisatie-documenten-openapi.yml
- filename: vng-realisatie-klantinteracties-openapi.yml
  format: yaml
  label: VNG Realisatie Klantinteracties
  slug: vng-realisatie-klantinteracties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vng-realisatie/openapi/vng-realisatie-klantinteracties-openapi.yml
- filename: vng-realisatie-notificaties-openapi.yml
  format: yaml
  label: VNG Realisatie Notification API
  slug: vng-realisatie-notificaties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vng-realisatie/openapi/vng-realisatie-notificaties-openapi.yml
- filename: vng-realisatie-referentielijsten-openapi.yml
  format: yaml
  label: VNG Realisatie Referentielijsten & Selectielijst API
  slug: vng-realisatie-referentielijsten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vng-realisatie/openapi/vng-realisatie-referentielijsten-openapi.yml
- filename: vng-realisatie-woz-bevragen-openapi.yml
  format: yaml
  label: VNG Realisatie BG IMWOZ WOZ
  slug: vng-realisatie-woz-bevragen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vng-realisatie/openapi/vng-realisatie-woz-bevragen-openapi.yml
- filename: vng-realisatie-zaken-openapi.yml
  format: yaml
  label: VNG Realisatie Zaken API
  slug: vng-realisatie-zaken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vng-realisatie/openapi/vng-realisatie-zaken-openapi.yml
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
  dnssec_validated: true
  domain: vng.nl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vng.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 21:05:18 2027 GMT
  host: standaarden.vng.nl
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 02:26:28 2027 GMT
  host: catalogi-api.vng.cloud
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 02:26:28 2027 GMT
  host: documenten-api.vng.cloud
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VNG Realisatie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VNG Realisatie, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: VNG Realisatie
provider_slug: vng-realisatie
slug: vng-realisatie-domain-security
source_filename: vng-realisatie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: standaarden.vng.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 21:05:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: catalogi-api.vng.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 02:26:28 2027 GMT\n  hsts: false\n- host: documenten-api.vng.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 02:26:28 2027 GMT\n  hsts: false\ndomains:\n- domain: vng.nl\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vng.cloud\n\
  \  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vng-realisatie/security/vng-realisatie-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- Municipalities
- Netherlands
- API Standards
- Common Ground
- Open Standard
- Public Sector
---
