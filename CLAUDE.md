# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Mole is a schemaless mock LDAP server written in Ruby. It is intended for testing LDAP client code without a real LDAP server. It supports basic LDAP operations (Bind, Add, Search, Modify, ModifyDN, Delete, Unbind) but does **not** support SSL/TLS or extensibleMatch filters.

## Goal

- Migrate from Ruby 2.0 to Ruby 3.4.1
- Resolve vulnerable dependencies flagged by Dependabot

## Commands

- Run tests: bundle exec rspec
- Security audit: bundle audit check --update
- Smoke test: ruby mole --port 3890

## Rules

- Keep changes small; run the tests after each task and commit only when they pass
- Do not change externally observable behavior (LDAP protocol responses)
- Never delete or skip tests to make the suite pass

## Running the Server

```bash
# As a standalone script (default: 127.0.0.1:3890)
ruby mole

# With options
ruby mole --host 0.0.0.0 --port 3890 --level debug --log /tmp/mole.log
```

## Tests

```bash
bundle install
bundle exec rspec                         # all specs
bundle exec rspec spec/net-ruby/bind_spec.rb  # single spec file
```

The `spec/net-ruby/` tests start a real `Mole::Server` on port 3890 and drive it with the `net-ldap` gem. The `spec/worker/` and `spec/asn1/` tests cover internal units directly without a network connection.

## Architecture

### Request/Response pipeline

`Mole::Server` accepts TCP connections (default 3890). For each connection it reads raw BER bytes via `Mole::Asn1::IO#fetch_ber`, decodes them with `OpenSSL::ASN1.decode`, then delegates to `Mole::Worker.handle(pdu)`.

`Mole::Worker.handle` calls:
1. `Request.parse(pdu)` — dispatches to a concrete request class (e.g. `Request::Bind`, `Request::Search`) based on the LDAP application tag number defined in `Worker::Tag::Application`.
2. `Response.create(request)` — instantiates the matching response class.

Each response class includes `AbstResponse`, which calls `execute` (implemented per subclass) and serializes the result back to DER using `OpenSSL::ASN1`.

### In-memory data store

All LDAP entries are held in a tree of `Entry::Entry` objects (private class inside `Mole::Worker::Entry`). The tree is rooted at `Entry.base` (a class variable). Subtree navigation uses `@children` (`IgnoreCaseHash`) keyed by RDN. All mutations go through `Mole::Worker::Entry` module functions (`add`, `modify`, `del`, `modify_dn`, `search`, `clear`) which synchronize on `Entry::Lock` (a `Mutex`).

The first entry added becomes the base DN. To reset state between tests call `server.clear`.

### Key module map

| Path | Role |
|---|---|
| `lib/mole/server.rb` | TCP accept loop, logging |
| `lib/mole/worker.rb` | Thin facade: parse + respond |
| `lib/mole/worker/request/` | One file per LDAP operation; `abst_request.rb` is the mixin |
| `lib/mole/worker/response/` | One file per LDAP operation; `abst_response.rb` is the mixin |
| `lib/mole/worker/entry/` | In-memory DN tree (`entry.rb`), attribute storage, case-insensitive hash |
| `lib/mole/worker/tag.rb` | `ReversibleHash` constants mapping LDAP tag numbers to symbols (RFC 4511) |
| `lib/mole/asn1/io.rb` | `fetch_ber` — reads a complete BER-encoded PDU from a socket |
| `lib/mole/worker/error/ldap_error.rb` | Hierarchy of LDAP error classes with RFC result codes |

### Embedding in tests

```ruby
require 'mole'
server = Mole::Server.new(port: 3890, level: 'error')
thread = server.listen(true)   # async=true returns a Thread

# ... run LDAP client code ...

server.clear    # reset entries between tests
server.close    # shut down; thread exits
thread.join
```
