## v0.3.3-legion.1

This release is upstream `v0.3.3` (`db7e7df6`) with one member:

- `dpop-proof-time-func`: `DefaultStrategy.TimeFunc` in `handler/rfc9449`,
  a per-instance clock for the DPoP proof 'iat' window. When it is nil the
  strategy reads `time.Now`, as upstream does, so a strategy that does not set
  it behaves as before. `TestStrategyValidateProofTimeFunc` covers it.

The series base, `base/v0.3.3`, is an empty commit on `v0.3.3`. The module path
stays `authelia.com/provider/oauth2`, so a consumer takes this release through
`replace authelia.com/provider/oauth2 => github.com/cybermonklabs/oauth2-provider v0.3.3-legion.1`.

Upstream pull request: none yet.
