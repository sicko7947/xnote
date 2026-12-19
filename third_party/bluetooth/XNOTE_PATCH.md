# Local patch

Vendored copy of `tinygo.org/x/bluetooth` v0.16.0 (firmware, examples and tests removed).

Only change: `adapter_darwin.go` creates the CoreBluetooth managers in `Enable()` instead of in the
`DefaultAdapter` package initializer. Upstream touches CoreBluetooth in every process that links the
package, so on macOS any app without Bluetooth permission got `SIGABRT` even for `list`, `status`
and `share`. Linux and the public API are unchanged. To drop the patch, remove the `replace` line in
`go.mod` once upstream makes initialization lazy.
