---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for the ReoGrid NuGet package feed
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ReoGrid Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReoGrid declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ReoGrid
provider_slug: reogrid-net
scheme_count: 1
schemes:
- evidence: Register the feed, with your portal email address as the user name and the token as the password
  header: Authorization
  how_to_obtain: Create a token under Access Tokens in the portal and use it as the password when registering the NuGet source
  location: header
  name: Basic Auth
  type: http-basic
slug: reogrid-net-authentication
source_filename: reogrid-net-authentication.yml
source_heading: Authentication Profile
source_url: https://reogrid.net/docs/v5/getting-started/overview/
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://reogrid.net/docs/v5/getting-started/overview/\nsources:\n- https://reogrid.net/docs/v5/getting-started/overview/\n- https://reogrid.net/docs/v5/getting-started/installation/\n- https://reogrid.net/docs/v5/getting-started/quick-start-winforms/\n- https://reogrid.net/docs/v5/getting-started/quick-start-wpf/\ndescription: Authentication for the ReoGrid NuGet package feed\nschemes:\n- type: http-basic\n  name: Basic Auth\n  evidence: Register the feed, with your portal email address as the user name and the token as the password\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token under Access Tokens in the portal and use it as the password when registering the NuGet source\ndocs: https://reogrid.net/docs/v5/getting-started/overview/\n"
source_yaml_url: https://artifacts.apis.io/reogrid-net/authentication/reogrid-net-authentication.yml
summary_line: 1 scheme
tags:
- Spreadsheets
- .NET
- Components
- Open Source
- Excel Compatible
---
