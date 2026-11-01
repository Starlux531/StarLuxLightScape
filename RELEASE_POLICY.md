# Release preparation policy

Status: HOLD. No installer or plugin payload uploads.

The upload gate opens only after the common license protocol, issuer, plugin runtime verifier, installer activation, direct-plugin activation, and relevant acceptance tests are complete, followed by explicit approval of the specific release.

The installer obtains and stores an issuer-signed license. The plugin core independently verifies the license at runtime. Skipping the installer must lead to the same activation and verification result.

The license-signing private key is never shipped to either client. Local DPAPI protection does not replace the issuer signature. Update signing and license signing use distinct keys and purposes.

The future publisher must default to local preparation. Before any upload, it must validate an explicit artifact allowlist, an acceptance record tied to exact payload hashes, and the selected release authorization. A draft or private release is still an upload.

No real activation keys, customer data, account tokens, private signing material, source trees, XP assets, or build directories belong in this repository.
