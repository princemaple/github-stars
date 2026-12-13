---
project: waraft
stars: 608
description: An Erlang implementation of RAFT from WhatsApp
url: https://github.com/WhatsApp/waraft
---

WhatsApp Raft - WARaft
======================

WARaft is an Erlang implementation of the Raft consensus algorithm for building replicated state machines. It has served as a consensus component in WhatsApp's large-scale, strongly consistent message-storage systems.

Features
--------

-   Raft-based consensus with leader election, replicated logs, strongly consistent reads, snapshots, and membership changes, including support for non-voting participants and witnesses.
-   Pluggable implementations for the replicated state machine, log, Raft RPC distribution, snapshot transport, log labels, and metrics.
-   Storage-oriented controls such as command batching, high- and low-priority queues, configurable backpressure, and optional leader read leases.
-   An illustrative partitioned key-value store showing how to build a storage service on WARaft.

The default ETS log and storage providers are intended for examples and tests. They are not durable across VM restarts; production deployments must supply durable providers.

Get Started
-----------

WARaft requires Erlang/OTP 28. Build it and run its checks with Rebar3:

rebar3 compile
rebar3 ct
rebar3 do dialyzer, xref

The following Erlang shell session starts a single-node WARaft cluster, then writes and reads a value. It uses a unique temporary data directory and the non-durable ETS providers, so it is suitable only as a local example.

% Load the WARaft records used below and start the application.
rr(wa\_raft\_server).
application:ensure\_all\_started(wa\_raft).

% Give the host application a unique data directory for this run.
application:set\_env(
    test\_app,
    raft\_database,
    filename:join(
        "/tmp",
        "wa\_raft\_quick\_start\_" ++ integer\_to\_list(erlang:system\_time(microsecond))
    )
).

% Start the WARaft supervisor without partitions, then add partition 1 of
% table "test". Production applications should place the WARaft supervisor
% under their own supervision tree rather than under kernel\_sup.
{ok, RaftSup} \= supervisor:start\_child(
    kernel\_sup,
    wa\_raft\_sup:child\_spec(test\_app, \[\])
).
wa\_raft\_sup:start\_partition(RaftSup, #{table \=> test, partition \=> 1}).

% A new partition remains stalled until it receives its initial configuration.
wa\_raft\_server:status(raft\_server\_test\_1, state).
Config \= wa\_raft\_server:make\_config(\[
    #raft\_identity{name \= raft\_server\_test\_1, node \= node()}
\]).
wa\_raft\_server:bootstrap(
    raft\_server\_test\_1,
    #raft\_log\_pos{index \= 1, term \= 1},
    Config,
    #{}
).

% A successful single-member bootstrap makes this server the leader.
wa\_raft\_server:status(raft\_server\_test\_1, state).

% Commit a write through the leader, then perform a strongly consistent read.
wa\_raft\_acceptor:commit(
    raft\_acceptor\_test\_1,
    {make\_ref(), {write, test, key, 1000}}
).
wa\_raft\_acceptor:read(raft\_acceptor\_test\_1, {read, test, key}).

A run produces output like this (process identifiers vary):

1\> rr(wa\_raft\_server).
\[raft\_application,raft\_identifier,raft\_identity,raft\_log,
 raft\_log\_pos,raft\_options,raft\_state\]
2\> application:ensure\_all\_started(wa\_raft).
{ok,\[wa\_raft\]}
3\> application:set\_env(test\_app, raft\_database, ...).
ok
4\> {ok, RaftSup} \= supervisor:start\_child(kernel\_sup, wa\_raft\_sup:child\_spec(test\_app, \[\])).
{ok,<0.89.0\>}
5\> wa\_raft\_sup:start\_partition(RaftSup, #{table \=> test, partition \=> 1}).
{ok,<0.90.0\>}
6\> wa\_raft\_server:status(raft\_server\_test\_1, state).
stalled
7\> Config \= wa\_raft\_server:make\_config(\[
       #raft\_identity{name \= raft\_server\_test\_1, node \= node()}
   \]).
#{version \=> 1,
  membership \=> \[{raft\_server\_test\_1,nonode@nohost}\],
  witness \=> \[\],
  participants \=> \[{raft\_server\_test\_1,nonode@nohost}\]}
8\> wa\_raft\_server:bootstrap(
       raft\_server\_test\_1,
       #raft\_log\_pos{index \= 1, term \= 1},
       Config,
       #{}
   ).
ok
9\> wa\_raft\_server:status(raft\_server\_test\_1, state).
leader
10\> wa\_raft\_acceptor:commit(
        raft\_acceptor\_test\_1,
        {make\_ref(), {write, test, key, 1000}}
    ).
ok
11\> wa\_raft\_acceptor:read(raft\_acceptor\_test\_1, {read, test, key}).
{ok,1000}

The `wa_raft` application starts services shared by all partitions. A host application owns a `wa_raft_sup` supervisor, and each partition runs a one-for-all process tree containing its queue, storage, log, Raft server, client acceptor, and transport cleanup worker. Applications submit reads and commits through `wa_raft_acceptor`, perform membership and lifecycle operations through `wa_raft_server`, and use `wa_raft_info` for local leader and health lookups.

A multi-node deployment starts the same partition on every participating node, installs the same membership configuration on each replica, and then triggers an election. The key-value store example illustrates partition routing and the storage callbacks; it is a teaching example rather than a production-ready distributed database.

Configuration
-------------

Partition module options in `wa_raft_sup:start_partition/2` take precedence over application environment defaults. Environment lookup searches the host application's `config_search_apps` in order (by default, just the host application), then the `wa_raft` environment.

Table-scoped settings support two forms in any searched application, including `wa_raft`:

-   `{table_overrides, #{Table => Value}}` overrides only the listed tables. For an unlisted table, lookup continues to the next application, then to the caller's default if no application supplies a value.
-   `{table_overrides, #{Table => Value}, AppDefault}` stops the search and uses `AppDefault` for unlisted tables. A plain value also stops the search and applies to every table.

Networking
----------

`raft_distribution_module` selects the provider whose `cast/3` callback delivers Raft consensus RPCs. `raft_transport_module` independently controls snapshot file transfer. Snapshot capacity prechecks and the authoritative manifest/admission handshake still use Erlang distribution, even with custom providers; replacing the consensus provider does not remove that networking requirement. The default `wa_raft_dist_transport` also uses Erlang distribution for file contents.

Leader placement
----------------

Positive `raft_election_weight` values from 1 to 10 bias election timing, not voting power: larger weights produce shorter election timeouts. This remains useful during failover, including with pre-vote enabled, but does not guarantee placement or move an established leader. Weight 0 suppresses normal election initiation and rejects incoming handovers; it does not make an existing leader resign. Out-of-range values retain the existing slow-timeout fallback and should not be used as placement settings.

Use `wa_raft_server:handover/2` to request a deliberate transfer to a particular replica. Handover avoids waiting for normal election timeouts but still requires suitable replication progress, an eligible recipient, and an election quorum. A successful return does not confirm that the recipient became leader; targeting the current leader is a no-op. `raft_leader_eligible` is the separate control for forbidding leadership and making an existing leader step down.

License
-------

WARaft is licensed under the Apache License 2.0.
