# boringtun 0.7.1 local patch

Upstream: https://github.com/cloudflare/boringtun, crates.io boringtun 0.7.1,
BSD-3-Clause (`LICENSE.md`; the SPDX headers in `src` are kept). Branch
`ferrum/boringtun-0.7.1` starts at upstream tag `boringtun-0.7.1`. ferrum
applies it workspace-wide through its root `[patch.crates-io]`; its users
are `xray-wireguard` and the WireGuard e2e tests.
Only the `noise` part is kept: `device`, `ffi`, `jni`, `serialization` and
`wireguard_ffi.h` are removed with their features (`device`, `ffi-bindings`,
`jni-bindings`) and the dependencies only they used, and `lib.rs` loses their
`mod` lines. `boringtun-cli` (it needs `device`) leaves the workspace. The
manifest also drops the bench, the dev-dependencies other than `etherparse`
(the noise tests) and the `staticlib`/`cdylib` crate types. Diff against
upstream: `git diff boringtun-0.7.1 -- . ':!boringtun/XRAY-PATCH.md'`.
Tests: `cargo test -p boringtun`.

## 1. Keepalive and preshared key of a live tunnel

`noise/timers.rs` (`Tunn::set_persistent_keepalive`), `noise/mod.rs`
(`Tunn::set_preshared_key`), `noise/handshake.rs`
(`Handshake::set_preshared_key`): boringtun keeps both private, so a change
needed a new `Tunn` and dropped the peer's sessions. wireguard-go's `IpcSet`
of a known public key (Xray's `AddUser`) changes them in place: the sessions
stay and the next handshake uses the new preshared key. A keepalive turned on
fires at the next timer tick. Tests:
`xray_wireguard` `device::tests::a_new_keepalive_or_preshared_key_keeps_the_session`
and the e2e `wireguard_inbound_re_add_keeps_the_session_like_the_go_server`.

## 2. x25519-dalek 3

`Cargo.toml`, `noise/handshake.rs`: upstream asks for x25519-dalek 2, which
brings curve25519-dalek 4 (RUSTSEC-2026-0620). Version 3 takes its keys from
the system with `ReusableSecret::random`, so no `rand_core` 0.6 generator is
passed in. ferrum has one curve25519-dalek with it.

## 3. The handshake timestamp counts like the other implementations

`noise/handshake.rs` (`TimeStamper::stamp`): upstream adds 37 s to the Unix
time in the TAI64N timestamp, the leap seconds of today; the Linux kernel and
wireguard-go add 10 s. A responder takes a handshake only if its timestamp is
later than the last one of the same key, so after a boringtun client another
implementation with that key was refused for up to 27 s. The base is 10 s now.
Test: ferrum's contract
`wire::wireguard::clients_of_one_key_take_turns`.
