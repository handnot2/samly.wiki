# Migrating from Samly v0.7.x to v0.8.0

Samly v0.8.0 adds support for multiple IdPs. The URL endpoints now include
the IdP id (some meaningful name defined in config).

+   Update dependency version in `mix.exs`
    -   `{:samly, git: "https://github.com/handnot2/samly.git", branch: "multi_idp"}`
    -   `{:samly, "~> 0.8"}` when this becomes available on hex.pm
+   Switch to the updated config parameters:
    ```elixir
    config :samly, Samly.Provider,
      base_url: "http://samly.howto:4003/sso", # use your info
      service_providers: [
        %{
          id: "sp1",
          #entity_id: "urn:my-host:my-id",
          certfile: "samly.crt",
          keyfile: "samly.pem"
        }
      ],
      identity_providers: [
        %{
          id: "idp1",   # any name you want to use - <idp-id> in the URL
          sp_id: "sp1",
          metadata_file: "idp_metadata.xml", # use correct file name
          #pre_session_create_pipeline: SamlyHowtoWeb.Plugs.SamlyPipeline, # optional - your pipeline module here
          use_redirect_for_req: false,
          sign_requests: true,
          sign_metadata: true,
          signed_assertion_in_resp: true,
          signed_envelopes_in_resp: true
        },
        # additional IdP here
      ]
    ```
+   Update signin/signout URI in your application UI. 
    -   `/sso/auth/signin` should be changed to
        `/sso/<idp-id>/auth/signin`
    -   `/sso/auth/signout` should be changed to
        `/sso/<idp-id>/auth/signout`
    -   `/sso/sp/metadata` should be changed to
        `/sso/<idp-id>/sp/metadata`
+   Update the SP SAML endpoint URL (with the idp-id) in the service provider registration in IdP
