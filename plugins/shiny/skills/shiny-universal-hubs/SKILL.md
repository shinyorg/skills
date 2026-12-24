---
name: shiny-universal-hubs
description: Generate code using Shiny.UniversalHubs - SignalR style hubs between nearby devices over any transport (Bluetooth LE, HTTP over WebSockets or Server-Sent Events + POST with mDNS and tunnels, Apple MultipeerConnectivity, Google Nearby Connections, or your own), with a source generated client proxy, typed pushes, client calls (the host awaits a client's answer), users, groups, streaming, contract export, per hub transports, serializers and BLE services, transport priority and runtime enable/disable, resume, files and media (HubFile and HubMedia - live audio/video packet pipes - as hub method arguments and results), dynamic hubs, client factories (several connections to one hub contract), real-time games (Shiny.UniversalHubs.Games - one object per match, ticks, players, join codes, the host's clock, interpolation) and a multi-hop mesh (Shiny.UniversalHubs.Mesh - signed broadcasts with catch-up, acked direct messages, requests, files and media channels across hops)
auto_invoke: true
triggers:
  - universal hubs
  - universalhubs
  - Shiny.UniversalHubs
  - Shiny.UniversalHubs.BluetoothLE
  - Shiny.UniversalHubs.Http
  - Shiny.UniversalHubs.AspNetCore
  - ASP.NET Core hubs
  - MapUniversalHubs
  - UseAspNetCore
  - UseAspNetCoreSse
  - AspNetCoreHostTransport
  - AspNetCoreSseHostTransport
  - AspNetCoreHubOptions
  - AspNetCoreContext
  - WebSockets over HTTP/2
  - RFC 8441
  - Shiny.UniversalHubs.Multipeer
  - Shiny.UniversalHubs.Nearby
  - hubs over transports
  - hub over ble
  - hub over wifi
  - signalr over ble
  - signalr between devices
  - device to device hub
  - local multiplayer
  - nearby multiplayer
  - offline hub
  - hub without network
  - UniversalHub
  - UniversalHubContract
  - UniversalHubContractAttribute
  - IHubContext
  - HubConnection
  - HubCallerContext
  - HubConnectedClient
  - AddUniversalServer
  - UniversalServerBuilder
  - UniversalHubBuilder
  - UniversalServerOptions
  - AddHub
  - UseBluetoothLE
  - UseHttp
  - UseMultipeer
  - UseNearby
  - UseHttpSse
  - HttpSseHostTransport
  - HttpSseClientTransport
  - HttpSseHubSettings
  - FallbackToServerSentEvents
  - serverSentEvents
  - hub without websockets
  - server-sent events hub
  - sse hub
  - websocket fallback
  - switchboard replacement
  - client calls
  - client results
  - host calls client
  - ClientCallTimeout
  - DynamicHubPush.Call
  - CallHandler
  - Clients.User
  - Clients.Users
  - GetUserId
  - hub authentication
  - hub access token
  - AccessToken
  - AllowUnencryptedToken
  - IHubAuthenticator
  - HubSignIn
  - RequireUser
  - hub permissions
  - hub authorization
  - HubRequires
  - IHubAuthorizer
  - hub filter
  - IHubFilter
  - hub pairing
  - pair devices
  - encrypt Bluetooth
  - RequirePairing
  - IHubPairings
  - PairedDevice
  - IHubKeyStore
  - HubKeyFiles
  - Context.User
  - UserId
  - DisconnectUser
  - HubDevice
  - Context.Device
  - ConnectionsOf
  - same device several hubs
  - which hubs is this device connected to
  - AcceptAsync
  - HttpHostTransport.AcceptAsync
  - ExternalServer
  - HostProperties
  - hub on my own HttpServer
  - mount hub on existing server
  - revoke device hub connection
  - hub client in Blazor WebAssembly
  - IHubAcceptor
  - HubAcceptContext
  - HubAcceptResult
  - server.Accept
  - AcceptTimeout
  - accept or reject hub client
  - hub authentication
  - authenticate before connect
  - Nearby authentication digits
  - Multipeer invitation context
  - Multipeer certificate verification
  - VerifyCertificates
  - InvitationContext
  - BleAcceptEvidence
  - NearbyAcceptEvidence
  - MultipeerAcceptEvidence
  - BLE bonded central
  - browser hub client
  - hub users
  - ExportHubContract
  - ExportHubContractAttribute
  - UniversalHubsContractsOutputPath
  - contract export
  - UseTransport
  - AddTransport
  - IUniversalHubHost
  - StartHub
  - StopHub
  - RunningTransports
  - GetRunningTransports
  - RunningChanged
  - IHubTransport
  - IHubBinding
  - IHubEndpoint
  - HubStreamInvocation
  - IHubPeerChannel
  - IHubClientTransport
  - HubClientContext
  - HubHostSighting
  - HubEndpoint
  - MeasureLatency
  - LatencyChanged
  - LatencyInterval
  - CanMeasureLatency
  - ReadSignalStrength
  - SignalStrength
  - hub latency
  - hub ping
  - ble rssi hub
  - L2CapLink
  - SecureL2CapLink
  - BleClientOptions
  - l2cap link
  - ble l2cap hub
  - IDynamicHubTransport
  - BleHostTransport
  - HttpHostTransport
  - MultipeerHostTransport
  - NearbyHostTransport
  - BleClientTransport
  - HttpClientTransport
  - MultipeerClientTransport
  - NearbyClientTransport
  - BleHubEndpoint
  - HttpHubEndpoint
  - MultipeerHubEndpoint
  - NearbyHubEndpoint
  - HttpHubHost
  - FromUrl
  - AddUniversalHubClient
  - IUniversalHubClient
  - IHubProxy
  - IHubConnection
  - UniversalHubClientOptions
  - Priority
  - HubConnectOptions
  - Prefer
  - Allow
  - Only
  - Solo
  - SetEnabled
  - DiscoverAll
  - HubHostInfo
  - scanFor
  - advertise
  - 16-bit uuid
  - ble advertisement overflow
  - IHubSerializer
  - JsonHubSerializer
  - MessagePackHubSerializer
  - Shiny.UniversalHubs.MessagePack
  - serializer mismatch
  - HubException
  - HubRemoteException
  - HubDisconnectedException
  - HubDisconnect
  - HubDisconnectReason
  - HubClientStatus
  - Reconnecting
  - ResumeWindow
  - AutomaticReconnect
  - KeepConnected
  - KeepTrying
  - WaitForConnected
  - KeepAliveTimeout
  - reconnect after host restart
  - HubTransferProgress
  - BluetoothLETransportOptions
  - HttpTransportOptions
  - HttpClientTransportOptions
  - AllowTunnel
  - AddQuickTunnel
  - NSBonjourServices
  - mdns service type
  - multipeer
  - multipeerconnectivity
  - nearby connections
  - NearbyProtocol
  - AllowDynamicHubs
  - IDynamicHubs
  - DynamicHubDefinition
  - IDynamicHubHandler
  - AddDynamicHubClients
  - IDynamicHubClients
  - SUH001
  - SUH002
  - SUH003
  - SUH004
  - SUH005
  - SUH006
  - SUH007
  - SUH008
  - SUH009
  - SUH010
  - SUH011
  - SUH012
  - SUH013
  - SUH014
  - SUH015
  - SUH016
  - HubFile
  - HubMedia
  - HubMediaMode
  - IHubMediaRooms
  - upload a file to a hub
  - download a file from a hub
  - group call over a hub
  - client streaming
  - IAsyncEnumerable hub argument
  - HubDelivery
  - one-way hub call
  - fire and forget hub method
  - latest state only
  - MaxMessagesPerSecond
  - hub compression
  - Compress hub messages
  - MaxMessageSize
  - AddUniversalHubClientFactory
  - IUniversalHubClientFactory
  - several connections to one hub
  - Shiny.UniversalHubs.Mesh
  - mesh
  - mesh network
  - multi-hop
  - multi hop messaging
  - off-grid messaging
  - relay messages between devices
  - IMesh
  - MeshIdentity
  - MeshBuilder
  - MeshOptions
  - MeshContract
  - MeshNode
  - MeshDirect
  - MeshBroadcast
  - MeshAll
  - ITwoWayTransportBuilder
  - HubDiagnostics
  - SlowCalls
  - SlowCallThreshold
  - OpenTelemetry
  - IMeterFactory
  - MaxConcurrentCalls
  - CallsInOrder
  - AllowedOrigins
  - IMeshTrust
  - end-to-end encryption between devices
  - MeshDeliveryException
  - MeshRequestException
  - MeshProtocol
  - server.Mesh
  - Shiny.UniversalHubs.Games
  - multiplayer game
  - real-time game
  - game loop
  - game tick
  - HubGame
  - AddGame
  - TickRate
  - HoldDroppedPlayers
  - CreateMatch
  - JoinMatch
  - join code
  - IGameMatches
  - Interpolator
  - HubClock
  - client.Clock
---

# Shiny.UniversalHubs

SignalR-style hubs between nearby devices, over any transport. A hub is written once and served over the transports it
picks; every client shares its groups and pushes whichever way it connected. Read `reference/api-reference.md` for the
full API.

## When to use

- Real-time messaging between devices that are near each other or on one network: local multiplayer games, chat,
  classroom / meeting tools, companion apps, device control - with or without a network.
- The user mentions Shiny.UniversalHubs, any of its packages, hubs over BLE / Wi-Fi / Multipeer / Nearby, or one of the
  triggers above.
- **Shiny.BluetoothLE.Hubs is gone** - it is `Shiny.UniversalHubs` + `Shiny.UniversalHubs.BluetoothLE`. Translate old code
  with the upgrade table at the end.

## Packages

| Package | Adds |
|---|---|
| `Shiny.UniversalHubs` | hubs, host, client, transport seams, protocols, source generator (net11.0) |
| `Shiny.UniversalHubs.BluetoothLE` | `UseBluetoothLE` - GATT characteristics and the L2CAP link; registers platform BLE stacks |
| `Shiny.UniversalHubs.Http` | `UseHttp` - a WebSocket per hub connection on Shiny.Net.HttpServer, mDNS, tunnels; `UseHttpSse` - the same over Server-Sent Events + POSTs (no WebSockets). Replaces the HttpServer Switchboard |
| `Shiny.UniversalHubs.AspNetCore` | `UseAspNetCore` / `UseAspNetCoreSse` + `app.MapUniversalHubs()` - hubs as ASP.NET Core endpoints on Kestrel, behind its auth; the HTTP wire, so `UseHttp` / `UseHttpSse` clients connect unchanged |
| `Shiny.UniversalHubs.Multipeer` | `UseMultipeer` - Apple only (iOS, Mac Catalyst, macOS) |
| `Shiny.UniversalHubs.Nearby` | `UseNearby` - Android, iOS, macOS |
| `Shiny.UniversalHubs.Mesh` | `server.Mesh<IChat, ChatNode>(...)` / `IMesh` - a multi-hop mesh over the transports above (net11.0) |
| `Shiny.UniversalHubs.Games` | `server.AddGame<ArenaGame>(...)` / `HubGame<TContract, TPlayer>` - real-time games (net11.0) |

Projects that declare contracts or hubs get the generator from the `Shiny.UniversalHubs` package.

## Contract and hub

```csharp
[UniversalHubContract]
public interface IGameHub
{
    Task<bool> Move(int cell);                                   // Task or Task<T>, optional trailing CancellationToken
    IAsyncEnumerable<Score> Scores(CancellationToken ct);        // streaming
    void Cheer(string emoji);                                    // one-way: nothing comes back
    event Action<GameState> StateChanged;                        // host -> client push (Action / Action<...>)
    Func<string, Task<bool>> Confirm { get; set; }               // client call: host asks, client answers
}

public class GameHub(IGameStore store) : UniversalHub<IGameHub>   // new instance + DI scope per call
{
    public async Task<bool> Move(int cell)
    {
        await this.Clients.All.StateChanged(await store.Apply(this.Context.ConnectionId, cell));
        return true;
    }

    public async IAsyncEnumerable<Score> Scores([EnumeratorCancellation] CancellationToken ct) { yield break; }
    public void Cheer(string emoji) { }

    public override Task OnConnectedAsync(HubConnection connection) => Task.CompletedTask;
    public override Task OnDisconnectedAsync(HubConnection connection, HubDisconnect disconnect) => Task.CompletedTask;
}
```

- `this.Context` (`HubCallerContext`: `ConnectionId`, `Client`, `Items`, `ConnectionAborted`, `Abort()`), `this.Clients`
  (`All`, `Others`, `Caller`, `Client(id)`, `Group(name)`, ...), `this.Groups`, `this.Connection`.
- Keep state in singletons or `Context.Items` - hub instances don't live between calls.
- Outside a hub: inject `IHubContext<GameHub>` (`Clients`, `Groups`, `ConnectedClients`, `Disconnect`, `Start`, `Stop`,
  `ClientConnected/Disconnected`).
- Method, event and client call names travel on the wire - renaming one breaks deployed clients.

### One-way calls and state (games, cursors, sensors)

```csharp
void Fire(int tick);                                                        // one-way: no answer, always arrives, in order
[HubDelivery(HubDelivery.Latest)] void Steer(float x, float y);             // only the newest matters
[HubDelivery(HubDelivery.Latest, Key = 0)] event Action<int, Pos> Moved;    // the newest per value of argument 0
```

- `void` = one-way call. The hub implements it as `void` or `Task` (use `Task` when it awaits, never `async void`), with an
  optional `CancellationToken` on the hub only. Failures are logged on the host and never reach the client.
- `HubDelivery.Reliable` (default), `Latest`, `Unreliable` (same as `Latest` today). Use `Latest` for anything sent many times
  a second where an old value is worthless; never for something that must arrive (a shot, a chat line).
- `[HubDelivery]` goes on `void` methods and events only. `Key` = the index of an argument that says which thing the message
  is about: a number, string, enum or Guid.
- `Latest` calls without a link are dropped; other one-way calls throw `HubDisconnectedException`. State pushes aren't held
  for resume. A client over `UniversalServerOptions.MaxQueuedBytes` (8 MB) is disconnected as `TooSlow`.
- Replaced over HTTP / SSE / the BLE L2CAP link. Multipeer, Nearby and BLE GATT deliver it like anything else.

### Files, media, client streams

Arguments and results of hub methods, on every transport, nothing to enable:

```csharp
Task<string> Upload(HubFile photo, string album);
Task<HubFile> Download(string id);
Task<HubMedia> JoinCall(string callId);
Task<int> Track(IAsyncEnumerable<GpsPoint> points);          // client stream
IAsyncEnumerable<string> Transcribe(IAsyncEnumerable<byte[]> audio, CancellationToken ct);
```

- `HubFile.FromPath(path, contentType?, properties?)` / `FromStream(stream, name, length?, ...)`; read with `OpenRead()` or
  `SaveTo(path)`, once; `Progress` (event), `Completion`. Dispose a received one (`await using`).
- Refuse a file by throwing `HubException` before reading: nothing is sent. Never store it under the sender's `Name`.
- Files from a path or a seekable stream carry on after a dropped link, with their call. Streams and media don't.
- `HubMedia` modes: `Live` (default, drops the oldest, raises `Dropped`), `Reliable`. `Send`, `Receive()` ->
  `HubMediaPacket(From, Data)`, `RelayTo(other)`, `Completion`.
- Group call: inject `IHubMediaRooms`, `return Task.FromResult(rooms.Get(callId).Join(this.Context.ConnectionId));`
- Limits: `hub.Files(maxSize)` (100 MB, null = none), `hub.Media(maxPacketSize, maxOpen)` (64 KB, 4).
- One file and one stream per call. Not inside other types, not in events or `void` methods (SUH013). Client calls can take
  and return files and media, not streams.
- `EnableFileTransfers`, `AuthorizeFile`, `UploadFile`, `DownloadFile`, `EnableMediaChannels`, `OpenMediaChannel`,
  `MediaChannelOpened` and `IHubMediaChannel` are gone in v4: never generate them. Translate old code to a hub method
  that takes or returns a `HubFile` / `HubMedia` (refuse a file by throwing `HubException`, where `AuthorizeFile` said no).

### Client calls (host -> client with an answer)

- A get/set delegate property returning `Task` / `Task<T>` (optional trailing `CancellationToken`). Client:
  `client.Hub.Confirm = async q => ...;`. Host: `bool ok = await this.Clients.Caller.Confirm("Resign?");` (also
  `Client(id)`, a user with one connection, `IHubContext.Clients...`).
- Exactly one recipient, else `InvalidOperationException`. Arrives after earlier pushes. Handler throws / not set ->
  `HubRemoteException` on the host; `UniversalServerOptions.ClientCallTimeout` (30 s) -> `TimeoutException` and the
  handler's token is cancelled; link drop -> `HubDisconnectedException` (never replayed on resume). Clients older than
  client calls aren't called (`HubException`). Every transport.
- Dynamic hubs: `DynamicHubPush.Call(name, args)` / `IDynamicHubCalls.CallHandler`.

### Users

- Signing in, every transport: client `o.AccessToken(ct => auth.GetToken(ct))` (null = nobody); host
  `server.Authenticate(async (token, ct) => principalOrNull)` (or an `IHubAuthenticator`; return `new HubSignIn(user, expires)`
  to set the expiry, else the `exp` claim); `hub.RequireUser()`. Hub: `Context.User` (`ClaimsPrincipal?`). The identity needs an
  authentication type. Tokens never go over unencrypted links (plain http on a LAN, GATT) without `o.AllowUnencryptedToken()`:
  recommend https rather than that. Expired without a new token (or one for another user) -> `HubDisconnectReason.SignInExpired`; a user with no NameIdentifier / `sub` / name can never renew or resume. Do NOT put tokens in
  `HubConnectOptions.Properties`.
- Pairing (no server, any transport, all traffic encrypted): both sides `Pairing(p => p.Confirm((device, code, ct) => ask))` on the
  server builder and client options, `hub.RequirePairing()`, and an `IHubKeyStore` in the container on both (over MAUI
  `SecureStorage` on phones, `HubKeyFiles(folder)` on desktop). NEVER return true from Confirm without a person comparing the code.
  A client with Pairing refuses hosts that can't pair. Hub: `Context.UserId` = the device's proven id, `Context.User.Identity.Name`
  = its self-chosen name. `IHubPairings.GetAll()` / `Forget(id)`. Failures throw `HubPairingException`. Not in a browser: use https.
  Pick it over `SecureL2CapLink` when identity matters; pick TLS + tokens when there is a server and accounts.
- `server.Configure(o => o.GetUserId = c => ...)` runs once per connection (before `OnConnectedAsync`); default = the
  authenticated `ClaimsPrincipal` name (HTTP request user, both HTTP transports), null on BLE/Multipeer/Nearby - derive it
  there from `c.Client.Properties` (handshake properties). Throwing refuses the client.
- `Clients.User(id)`, `Clients.Users(a, b)` (case-sensitive, every transport), `Context.UserId`,
  `HubConnection.UserId`, `HubConnectedClient.UserId`, `IHubContext.DisconnectUser(id, reason)` (returns the count).
- `IHubContext.Disconnect(c => ..., reason)` closes every connection a predicate picks (returns the count).

### Who may call what (permissions and filters)

- `[HubRequires("chat.kick")]` (permission) / `[HubRequires(Role = "admin")]` (role of `Context.User`) on the hub class or its
  methods, NEVER on the contract. Several: all hold. Permissions need `server.Authorize((call, permission, ct) => ValueTask<bool>)`,
  `Authorize<T>()` or `Authorize(sp => ...)` with an `IHubAuthorizer`; registration throws without one. Asked at every call, so cache.
  Refused -> `HubRemoteException` with `RemoteErrorType == HubRemoteException.NotAllowed`. Dynamic hubs:
  `new DynamicHubDefinition("x").Requires(method, permission, role)` (null method = all).
- Checks that depend on the arguments go in the method: throw a `HubException`.
- `server.Filter<T>()` (every hub) / `hub.Filter<T>()`, or a factory, or `async (context, next) => ...`: an `IHubFilter` around every
  call, one-way call and stream, after `[HubRequires]`. One instance, thread safe. Call `next(context)` once; throw to refuse. Has
  `Hub`, `Method`, `IsStream`, `Client`, `User`, `Transport`, `Services`, `CancellationToken`, not the arguments. Don't use one for
  who gets in (that's `Accept`), or on a hub with high-rate game input.

### Who gets in (accept / authentication)

One acceptor per server, called by every transport **before a hub session exists**, with what that transport can vouch
for. Accept with the identity the app decided on (becomes `HostProperties`) or refuse:

```csharp
server
    .Configure(o => o.GetUserId = c => c.HostProperties.GetValueOrDefault("device"))
    .Accept(async (ctx, ct) => ctx switch
    {
        _ when ctx.HttpContext() is { } http => Auth(http) is { } id ? HubAcceptResult.Accept(new Dictionary<string, string> { ["device"] = id }) : HubAcceptResult.Unauthenticated("Sign in"),
        _ when ctx.Nearby() is { } nb => await ConfirmDigits(nb.AuthenticationDigits, ct) ? HubAcceptResult.Accept() : HubAcceptResult.Reject("Declined"),
        _ when ctx.Multipeer() is { } mc => Paired(mc.Context) ? HubAcceptResult.Accept() : HubAcceptResult.Reject("Unpaired"),
        _ when ctx.BluetoothLE() is { Bonded: false } => HubAcceptResult.Reject("Pair first"),
        _ => HubAcceptResult.Accept()
    });
// or server.Accept<MyAcceptor>() - an IHubAcceptor from DI: ValueTask<HubAcceptResult> AcceptAsync(HubAcceptContext, CancellationToken)
```

- `HubAcceptContext(Transport, RemoteId)` + `Hub` (IHubBinding, null when unknown - always on Nearby), `HubName`,
  `RemoteName`, `Properties` (the client's handshake properties - BLE only, the others decide before the handshake),
  `Evidence` / `Get<T>()`. `HubAcceptResult.Accept(hostProperties?)`, `.Reject(reason)` (HTTP 403),
  `.Unauthenticated(reason)` (HTTP 401), `.Accepted`.
- Where each decides: **HTTP/SSE** on the request before the upgrade, also for `AcceptAsync` (404 → acceptor → 400;
  AcceptAsync's own properties win over the acceptor's on a key clash); evidence `ctx.HttpContext()` (headers,
  `Connection.ClientCertificate`, remote address). **Multipeer** before the invitation is answered (the client's
  invitation names the hub); `ctx.Multipeer()`: `DisplayName`, `Context` (`MultipeerClientOptions.InvitationContext`),
  `CertificateChain` (DER; only with `MultipeerHostOptions.VerifyCertificates`, which decides in MCSession's certificate
  check; empty = none presented; `SecurityIdentity` = [SecIdentity, SecCertificate...] on either side). **Nearby** per
  device, before its connection is accepted (or its first hub session over a connection this device made; asked again
  once its sessions here have all closed); `ctx.Nearby()`: `EndpointId`, `EndpointName`, `AuthenticationDigits`,
  `RawAuthenticationToken` (Android), `Incoming`. **BLE** at each hub handshake (GATT and the L2CAP link);
  `ctx.BluetoothLE()`: `CentralId`, `Central`, `L2CapLink`, `Bonded` (Android only, else null), `Encrypted` (true only
  for an Android L2CAP link with `SecureL2CapLink`, else null).
- Waits up to `UniversalServerOptions.AcceptTimeout` (30 s) - then, or on an exception, refused ("Not accepted in time" /
  "Not accepted"). A resume asks again but keeps the first HostProperties. `ValidateClient` still runs after.
- Revoke: refuse in the acceptor, then `hubContext.Disconnect(c => c.HostProperties.GetValueOrDefault("device") == id)`.
- No acceptor: nothing changes. Custom transports ask `IUniversalHubHost.Accept(context, ct)` before a session and put
  `HostProperties` on `HandshakeInfo`.

### Contract export (no shared assembly)

`[UniversalHubContract, ExportHubContract(Namespace = "X.Contracts")]` + `<UniversalHubsContractsOutputPath>` in the
project: each build writes `{Namespace}.{Contract}.Contract.g.cs` (interface, the project's records/classes/structs/enums
it uses, `{Name}ContractJsonContext`) there. The client compiles it and gets its proxy. SUH011 warns about types it can't
copy (generic, nested, abstract, base class, name clash).

## Host

```csharp
services.AddUniversalServer(server => server
    .Configure(o => { o.LocalName = "Host"; })
    .Multipeer("mygame-mc")
    .Nearby("com.mycompany.mygame")
    .AddHub<GameHub>("game", hub => hub
        .MaxClients(6)
        .ValidateClient(info => info.Name == null ? "Name required" : null)
        .UseHttp("_mygame._tcp")
        .UseMultipeer()
        .UseNearby()
        .UseBluetoothLE("180D", "6e400002-b5a3-f393-e0a9-e50e24dcca9e")));

await host.Start();                                   // IUniversalHubHost: every hub on its transports
await host.Stop<BleHostTransport>();                  // one transport off
await host.StartHub<GameHub, HttpHostTransport>();
```

Rules:
- `AddUniversalServer` once per app; every hub inside it. Hub names: 1-64 of letters, digits, `.`, `_`, `-`; unique.
- A hub needs at least one transport; a transport set up must be used by a hub (unless dynamic hubs are allowed).
- A transport that can't start is skipped while another starts; one the platform lacks reports `IsSupported = false`.
- In a hub: `connection.Transport is BleHostTransport`, `connection.Peripheral()`, `connection.HttpContext()`,
  `connection.MultipeerPeer()`, `connection.NearbyPeer()`.
- One device, several hubs: `Context.Device` (`HubDevice`: `Id`, `IsPaired`, `RadioId`) and
  `host.ConnectionsOf(device)` (inject `IUniversalHubHost`) for the hubs it has open here. Paired = proven, every transport;
  BLE (`ble:{central}`, L2CAP and GATT alike) and Nearby (`nearby:{endpoint}`) = the radio's word; HTTP and Multipeer = null.

### Limits, errors, metrics
- `hub.MaxConcurrentCalls(16)` (default, per client; next 64 wait, then `HubRemoteException.TooManyCalls`),
  `hub.Compress<HttpHostTransport>(minSize: 1024)` (Deflate for calls, results and pushes over one transport, both ways;
  off by default; never files or media; not for hubs that send a secret beside text a stranger chose),
  `hub.MaxConcurrentStreams(16)`, `hub.MaxMessagesPerSecond(100)` (off by default; one-way calls past it are dropped), `hub.CallsInOrder()` (one at a time, in order; don't await something that needs another
  call from the same client).
- **Throw `HubException` for anything a client should read.** Other exceptions reach it as `HubCallFailed` with an id from the
  host's log - also from `OnConnectedAsync`, `OnRenamedAsync`, `GetUserId`. `hub.DetailedErrors()` for development only.
- A hub with no acceptor and no `ValidateClient` logs a warning at start; `hub.AllowAnyone()` when that is intended.
- `UniversalServerOptions.HandshakeTimeout` (10 s) and `MaxPendingHandshakes` (32) bound connections that never hand-shake.
- Malformed messages are the library's to refuse. Argument values are the hub's: a client can send anything the type allows,
  `null` included, so check them as in a web API.
- Web pages from another origin get 403: `server.Http(o => o.AllowedOrigins("https://app.example.com"))` (a Blazor dev server
  needs it), `AllowAnyOrigin()`. Native apps aren't affected. Applies to `AcceptAsync` / `OpenAsync` too.
- OpenTelemetry: `AddMeter(HubDiagnostics.Name)`, `AddSource(HubDiagnostics.Name)`. The Meter comes from the app's
  `IMeterFactory` when the container has one (a .NET host does); otherwise one shared Meter. Same name either way.
- Traces: a call is a Client span on the app (`{registered name}/{Method}`) and a Server span on the host
  (`{HubClass}/{Method}`) that hangs under it - the client sends its span with the call, on every first-party transport,
  only to a host that announced it reads one. Connect, acceptor and client calls are spans too. Errors by type only.
- Slow calls: `server.Configure(o => o.SlowCallThreshold = TimeSpan.FromSeconds(1))` or `hub.SlowCalls(TimeSpan)`
  (`TimeSpan.Zero` = off for that hub) logs a warning per slow call and counts `shiny.hubs.call.slow`. Not streams.
- Host metrics: `call.duration`, `call.slow`, `call.refused`, `handshake.duration`, `accept.duration`,
  `connection.duration` (by `reason`), `connection.resume` (by `outcome`), `client_call.duration`, `push.sent`, `io`,
  `queued`, `lanes`, `connections`. Client: `client.call.duration`, `client.connect.duration`, `client.disconnect`,
  `client.reconnect`, `client.push.received`, `client.round_trip`. All prefixed `shiny.hubs.`; tags never name a
  connection or user.

### BLE specifics

- Each hub is a characteristic in a service it picks; hubs may share one.
- `UseBluetoothLE(service, characteristic, advertise: true)`. Every advertised service (running or not) must fit one
  31-byte advertisement - registration throws otherwise. One 128-bit UUID fits; two don't. Prefer 16/32-bit UUIDs
  (`"180D"`, `"ABCD1234"`), a shared service, or `advertise: false`.
- A stopped hub's service leaves the advertisement unless another running hub shares it.
- Unadvertised hubs: the client sets `scanFor:` (another advertised service of the host) or uses another transport.
- `server.BluetoothLE(o => ...)`: `ClientSweepInterval`, `DynamicServiceUuid`, `L2CapLink`, `SecureL2CapLink`. On plain .NET / macOS AppKit register `IBleManager` /
  `IBleHostingManager` yourself.
- The L2CAP link (3.1+, on by default): every hub client on a device shares ONE L2CAP channel carrying calls, pushes,
  files and media at L2CAP speed; GATT frames are the automatic fallback (old host, no L2CAP, `L2CapLink = false`).
  Client opt-out: `UseBluetoothLE(svc, chr, o => o.L2CapLink = false)`. Over GATT frames files and media go in the frames.

### HTTP specifics

- `UseHttp(mdnsServiceType, allowTunnel)`; `server.Http(o => BasePath / Advertise / ServiceType / ManageHttpServer /
  DynamicServiceTypes)`; `server.HttpServer(http => ...)` for the server itself (e.g. `AddQuickTunnel()`).
- WebSocket at `{BasePath}/{hub name}`; the peer-link session inside carries calls, pushes, resume, files and media.
- Through a tunnel, a hub without `allowTunnel` is 404. Authenticate with `connection.HttpContext()?.User`.
- **Without WebSockets** (proxies/firewalls that block upgrades): `hub.UseHttpSse(type, allowTunnel)` or
  `hub.UseHttp(type, serverSentEvents: true)` for both; client `o.UseHttpSse(type)` or
  `o.UseHttp(type, h => h.FallbackToServerSentEvents = true)` (SSE after the WebSocket fails). `GET {BasePath}/{hub}/sse`
  streams frames, `POST .../sse/{line}` sends them (each through the server's middleware/auth; another user -> 403).
  Same HttpServer and mDNS advertisement (TXT `sse=`), connection ids `sse:`. `HttpSseHostTransport` /
  `HttpSseClientTransport` are their own types (priority, Prefer, Disable). `server.HttpSse()` for dynamic hubs.
- Clients reach a known address with `HttpHubHost.FromUrl(uri)`.
- **On the app's own HttpServer** (one it builds/rebuilds, its own auth and Origin checks): `server.Http(o => o.ExternalServer = true)`
  (no HttpServer registered, no route, no mDNS, no server start/stop; WebSocket hubs only - `UseHttpSse` /
  `server.HttpServer(...)` with it throw), then in the app's route, after its checks:
  `await sp.GetRequiredService<HttpHostTransport>().AcceptAsync(ctx, hubName, new Dictionary<string, string> { ["device"] = id })`
  (map it with `new DisableRequestTimeoutAttribute()`). 404 unknown hub, 400 not an upgrade, a stopped hub refused in the
  handshake. The properties become `HubConnectedClient.HostProperties` / `HubConnection.HostProperties` - trusted, never
  on the wire - seen by `ValidateClient` (`info.HostProperties`), `GetUserId` (`c => c.HostProperties["device"]`) and
  `OnConnectedAsync`. Revoke: `hubContext.Disconnect(c => c.HostProperties.GetValueOrDefault("device") == id, "Revoked")`
  (returns the count, held connections too) after refusing the identity in your checks.
- **Browser (Blazor WebAssembly) clients:** `o.UseHttp()` + `HttpHubHost.FromUrl(...)` works trimmed over the browser's
  WebSocket (no mDNS there). A browser WebSocket can't set headers: send credentials in the handshake
  (`new HubConnectOptions("Phone", Properties: new() { ["token"] = t })`) and check `info.Properties` in `ValidateClient`.

### ASP.NET Core specifics

```csharp
builder.Services.AddUniversalServer(server => server
    .AspNetCore(o => o.AllowedOrigins("https://app.example.com"))    // optional: origins, KeepAliveInterval, StartWithApp
    .AddHub<ChatHub>("chat", h => h.UseAspNetCore(serverSentEvents: true)));   // or UseAspNetCoreSse() alone
var app = builder.Build();
app.UseWebSockets();
app.UseAuthentication(); app.UseAuthorization();
app.MapUniversalHubs("/hubs").RequireAuthorization();   // the route group: any endpoint convention
```

- Clients: `o.UseHttp()` / `o.UseHttpSse()` + `HttpHubHost.FromUrl(new Uri("https://api.example.com"))` - no client package.
- WebSockets over HTTP/2: `o.UseHttp(h => h.Http2 = true)` - all hub connections to a host share one TCP connection
  (negotiated over https; plain http needs a Kestrel endpoint with `Protocols = HttpProtocols.Http2`). Hosts without it
  (Shiny.Net.HttpServer) get HTTP/1.1, remembered per address. Ignored in a browser.
- ASP.NET Core's `User` is the hub's `Context.User` (user id = its name by default). Acceptor: `ctx.AspNetCoreContext()`
  (the request, before the upgrade); hub: `Connection.AspNetCoreContext()`.
- Own routes: `AspNetCoreHostTransport.AcceptAsync(ctx, hub, properties)`, `AspNetCoreSseHostTransport.OpenAsync` /
  `PostAsync` / `HangUpAsync` - `properties` become `HostProperties`.
- Hubs start with the app and stop in `IHostedLifecycleService.StoppingAsync` (before Kestrel drains). `server.AspNetCore()`
  for dynamic hubs. No mDNS or tunnels. `DisplayName`s are `HTTP` / `HTTP (SSE)`; the types are their own, so a hub can
  be served on both Shiny.Net.HttpServer and ASP.NET Core. Connection ids `aspws:` / `aspsse:`.

### Custom transports

Implement `IHubTransport` (`DisplayName`, `IsSupported`, `IsRunning`, `Start`, `Stop`, optional `HostRenamed`) and add it
with `hub.UseTransport<MyTransport>(settings)` (read back via `hub.GetSettings<T>()`); DI constructs it. It talks to each
hub through `IHubBinding.Endpoint` (`IHubEndpoint`) with an `IHubPeerChannel` per client (implement `Transport` and
`GetFeature` so `HubConnection` can describe the client). Client side: `IHubClientTransport` (`Discover` returns
`HubHostSighting`s with your `HubEndpoint` subclass; `Connect` calls `HubClientContext.Connect(events => link)` with an
`IHubConnectionTransport`), added with `o.UseTransport(sp => new MyClientTransport(...))`.

## Client

```csharp
services.AddUniversalHubClient<IGameHub>("game", o => o
    .UseHttp("_mygame._tcp")
    .UseMultipeer("mygame-mc")
    .UseNearby("com.mycompany.mygame")
    .UseBluetoothLE("180D", "6e400002-b5a3-f393-e0a9-e50e24dcca9e")
    .Priority<NearbyClientTransport, HttpClientTransport>());      // optional; default = Use… order

using var scan = client.DiscoverAll().Subscribe(host => { /* host.Transports, host.Endpoint<BleHubEndpoint>()?.Rssi */ });   // leaves out this app's own server (by HostId)
await client.Connect(host, new HubConnectOptions("Allan").Prefer<BleClientTransport>());
await client.Hub.Move(4);
await client.Disable<BleClientTransport>();       // Enable / Solo / IsEnabled / EnabledChanged
```

- Connect tries the host's transports in priority order; refusals (full, ValidateClient, serializer mismatch) are not
  retried. `Allow<T>()` restricts, `Only<T>()` = just that one.
- `client.Transport` is the transport in use; `Status`, `StatusChanged`, `Disconnected`, `Rename`, files and
  media work on every transport.
- HTTP client options: `UseHttp(type, h => { h.ConnectTimeout; h.RediscoverTimeout; h.MessageHandlerFactory; h.MaxMessageSize; h.KeepAliveInterval; h.KeepAliveTimeout; })`.
- Several connections to one contract (one per host): `services.AddUniversalHubClientFactory<IGameHub>("game", o => ...)`,
  then `IUniversalHubClientFactory<IGameHub>.Create()` - a new client with its own transports each call. Disconnect each
  when done.

## Games (Shiny.UniversalHubs.Games)

For anything that moves on by itself or keeps state for a whole session, use a `HubGame` instead of a hub plus a singleton
with locks. One instance per match, from its first client to its last.

```csharp
public class ArenaGame : HubGame<IArena, Player>              // Player: a class of the app's, never sent to anyone
{
    readonly World world = new();                             // state in plain fields, no locks

    public Task<Welcome> Join(string name)
    {
        this.Player = this.world.Spawn(name);                 // connecting makes nobody a player, setting this does
        return Task.FromResult(new Welcome(this.Player.Id, this.TickRate));
    }

    public void Steer(Steering input) => this.Player.Input = input;

    protected override void OnTick(GameTick tick)
    {
        this.world.Step(tick.Delta);
        this.Clients.All.World(this.world.Snapshot(tick.Time));
    }

    protected override void OnPlayerDropped(Player player) => player.Input = default;
    protected override void OnPlayerLeft(Player player) => this.world.Remove(player);
}

server.AddGame<ArenaGame>("arena", game => game
    .TickRate(30).MaxClients(8).HoldDroppedPlayers(TimeSpan.FromSeconds(15))
    .Serializer(new MessagePackHubSerializer())
    .UseHttp("_arena._tcp"));
// several matches: .Matches(50), then client.CreateMatch(host) -> code, client.JoinMatch(host, code)

var view = new Interpolator<Snapshot>(client.Clock, Snapshot.Lerp, x => x.Time);   // client: draw view.Now at every frame
client.Hub.World += view.Add;
```

- Use `AddGame`, not `AddHub`, for a `HubGame`; `TickRate`, `HoldDroppedPlayers` and `Matches` throw on anything else.
- Contract: input as `void` + `[HubDelivery(HubDelivery.Latest)]`, state events `Latest`, one-off actions plain `void`.
- Never block, never `ConfigureAwait(false)` in a game. After an await other calls and ticks have run: check again.
- Move by `tick.Delta` (missed ticks aren't replayed) and cap it; stamp snapshots with `tick.Time`, not the time of day.
- Don't guard methods against players who haven't joined: reading `Player` stops such a call.
- Set up in `OnStarted`, not the constructor, whatever needs `Clients`, `Match` or `TickRate`.
- From outside: `IGameMatches<ArenaGame>` (`All`, `Run(code, game => ...)`, `End(code)`), the code is "" without `Matches`.
- HTTP for real-time. SSE, Multipeer, Nearby and BLE run the same game at lower rates; BLE is for turn-based games.

## Mesh (Shiny.UniversalHubs.Mesh)

Devices out of each other's range talk through the ones between them. Every node hosts the mesh's link hub and dials a
few neighbours; messages hop from neighbour to neighbour, signed by their author.

```csharp
[MeshContract]
public interface IChat
{
    Task Post(string text);                                        // everyone, or one node
    [MeshDirect] Task Note(string text);                           // one node only
    [MeshBroadcast(MaxHops = 2, CatchUp = false)] Task Typing();   // goes 2 links, and isn't kept for late comers
    Task<Pong> Ping();                                             // one node: it answers,
    Task Photo(HubFile photo);                                     // or takes a file
    Task Call(HubMedia media);                                     // or media
}

public class ChatNode(ChatStore store) : MeshNode<IChat>           // what this device does; a new one per message, like a hub
{
    public Task Post(string text) => store.AddPost(this.Context.NodeId, text, this.Context.Hops);
    public Task Note(string text) => this.Sender.Note("Got it");   // also this.All, this.Node(id), this.Mesh
    ...
}

services.AddUniversalServer(server => server
    .Mesh<IChat, ChatNode>("fieldnet", mesh => mesh                // each transport once: it hosts and connects
        .UseHttp().UseMultipeer().UseNearby().UseBluetoothLE()));

await mesh.Start();                                                // IMesh
await mesh.All<IChat>().Post("Anyone at camp 2?");
var bob = mesh.Node<IChat>(bobsNodeId);
await bob.Note("On my way");                                       // done once Bob's device has it
var pong = await bob.Ping();
await bob.Photo(HubFile.FromPath(path));
```

- `MeshNode<T>` has `Context` (`NodeId`, `Hops`, `Sent`, `IsBroadcast`), `Sender`, `All`, `Node(id)`, `Mesh`. State goes in a singleton.
- Contract methods return `Task` / `Task<T>`, token last. No `void`, events, properties or `IAsyncEnumerable`. A result, `HubFile`
  or `HubMedia` means one node only; the others are also on `mesh.All<T>()`, unless `[MeshDirect]`.
- Optional: `.Configure(o => ...)`, `.Serializer(...)` (one for the whole mesh, default the app's JSON - register the types' context with
  `Json.AddContext`), `.Identity(...)` (default: kept in `IHubKeyStore`, else a file), `.Trust<T>()`. One mesh per server.
- Names from the mesh name (max 12 characters): iOS `NSBonjourServices` needs `_{name}._tcp`, `_{name}-mc._tcp`, `_{name}-mc._udp`, and for
  Nearby `NearbyProtocol.BonjourServices(serviceId)`. `UseNearby` defaults to the app's id: pass one when it differs between platforms.
- Calls to one node are always encrypted end to end; broadcasts never are. Don't broadcast secrets.
- `MeshDeliveryException` = not reached within `DeliveryTimeout`; `MeshRequestException` = the method threw. Only a `HubException`'s message travels.
- An author's messages start in order and may overlap. Late joiners catch up on broadcasts (`StoreCapacity`, `StoreLifetime`).
- Who may link is the server's acceptor (the dialer's node id is in the `mesh.node` handshake property, proven after).
- A custom transport joins a mesh with an extension method on `ITwoWayTransportBuilder` that calls `AddTransport(hub => ..., client => ...)`.

## Serializers

`IHubSerializer` (`Name`, `Serialize<T>`, `Deserialize<T>`); default `JsonHubSerializer` ("json", Shiny's AOT JSON - add
your `JsonSerializerContext` with `Json.AddContext(...)`). Per transport: `hub.Serializer<BleHostTransport>(x)` +
`o.Serializer<BleClientTransport>(x)`; per hub: `hub.Serializer(x)` + `o.Serializer(x)`; or the app's, from DI.

- Negotiated by `Name` at connect: client offers transport's, own, app's, JSON; the host picks the first it has. JSON is
  always there, so nothing is refused between v4 apps. With `UseHttp(serverSentEvents: true)` set it for `HttpHostTransport`
  and `HttpSseHostTransport`. A serializer for a transport that isn't set up throws at registration.
- MessagePack: package `Shiny.UniversalHubs.MessagePack`, `new MessagePackHubSerializer()`. Contract types need
  `[MessagePackObject]` + `[Key(n)]` (`[property: Key(0)]` on records); root-only types (`List<Player>`, `Player[]`) need
  `[MessagePackSerializable<List<Player>>] partial class Roots;`. Keep the JSON context too: it is the fallback.
- Client calls (`await Clients.Caller.X()`) inside `OnConnectedAsync` throw for a client that offered several formats.
- Dynamic hubs are JSON.

## Resume, disconnects, files, media

- Dropped links resume as the same connection within `UniversalServerOptions.ResumeWindow` (30 s), missed pushes
  replayed (`ResumeBufferSize` 128). Client status `Reconnecting` meanwhile; `AutomaticReconnect` on the client options.
- A client the host disconnected while it was away learns it on its return: `Disconnected` is `ServerDisconnect` (or
  `SignInExpired`), not `ClientTimeout`.
- When a resume can't happen (host restarted or stopped, window ran out) the client is `Disconnected`.
  `o.KeepConnected = true` connects to the same host again as a new connection (1 s, doubling to 30 s, through
  refusals), until the app calls `Disconnect` / `Connect`s to another host; not after `ServerDisconnect`, `SignInExpired`, a refused
  sign-in or a failed pairing. Disabling the transport in use goes on over the others. Rejoin groups and re-subscribe in `Connected`. Don't write a ping watchdog for this.
- `Connect` is safe to call from anywhere, repeatedly: to the host it is connected or connecting to (same
  `HubHostInfo.Key`, incl. a resume or KeepConnected's tries) it waits and returns once connected; to another host it
  replaces a connect under way (that one throws `OperationCanceledException`) but throws `InvalidOperationException`
  over a live connection. After `Disconnect`, no earlier `Connect` succeeds. Don't write connect gates, retry loops or
  "generation" counters around it.
- `new HubConnectOptions(...) { KeepTrying = true }`: a first connect retries (KeepConnected's waits) until the host
  answers instead of throwing. `client.WaitForConnected(ct)` waits through any connect/resume/retry, throws
  `HubDisconnectedException` when nothing is trying.
- HTTP notices a silent host: after `h.KeepAliveInterval` (15 s) of quiet the client asks for an answer, and gives the
  link up with nothing back in `h.KeepAliveTimeout` (20 s). WebSocket and SSE, browser too; any data counts.
  `Timeout.InfiniteTimeSpan` turns it off.
- `HubDisconnect(Reason, Message)`: `ClientDisconnect`, `ClientTimeout`, `ServerDisconnect`, `ServerShutdown`,
  `ConnectionFailed`.
- Link quality: `client.MeasureLatency()` / `Latency` / `LatencyChanged` on every transport (or
  `o.LatencyInterval = TimeSpan.FromSeconds(2)` at registration; off by default); `client.ReadSignalStrength()` is dBm
  over BLE, null elsewhere; `host.SignalStrength` at discovery. `CanMeasureLatency` is false for hosts before 3.1.

## Dynamic hubs

```csharp
server.AllowDynamicHubs(o => o.MaxHubs = 6).Http(o => o.DynamicServiceTypes.Add("_mygame._tcp"));
var hub = dynamicHubs.Add(new DynamicHubDefinition("trivia").UseHttp("_mygame._tcp").UseBluetoothLE(characteristic), handler);
await hub.Start();
// clients without a contract
services.AddDynamicHubClients(o => o.UseHttp());
var client = dynamicClients.Create("trivia", o => o.UseHttp("_mygame._tcp"));
await client.Hub.Invoke("Answer", [json]);
```

## Generator diagnostics

| Id | Meaning |
|---|---|
| SUH001 | The hub doesn't implement a contract method |
| SUH002 | Unsupported hub method return type (use void, Task, Task<T>, IAsyncEnumerable<T>) |
| SUH003 | Hub methods can't be overloaded |
| SUH004 | Unsupported hub event (use Action / Action<...>) |
| SUH005 | The hub's contract isn't marked [UniversalHubContract] |
| SUH006 | Unsupported hub method signature |
| SUH007 | A contract declares an indexer or a non-delegate property (only methods, Action events and client calls) |
| SUH008 | Hub contracts can't be generic |
| SUH009 | A contract member name collides with the generated proxy (Hub, OnPush, ...) or is used twice (method, event, client call) |
| SUH010 | Unsupported client call (needs get/set, a delegate returning Task / Task<T>, by-value parameters, token last) |
| SUH011 | (warning) A type left out of an exported contract - the client declares it itself |
| SUH012 | `[HubDelivery]` that makes no sense: on a method that returns something, a `Key` with `Reliable`, or a `Key` that isn't an argument of a number, string, enum or Guid type |
| SUH013 | A `HubFile`, `HubMedia` or stream where it can't work: inside another type, in an event or `void` method, two files or streams in one call, a stream inside a `Task` |
| SUH014 | A member a mesh contract can't have: an event, property, `void` method or stream |
| SUH015 | `[MeshBroadcast]` with `[MeshDirect]`, on a method only one node can take, or `MaxHops` outside 1-255 |
| SUH016 | `[HubRequires]` that would do nothing: on a contract, a class that isn't a hub, a method no client can call, or without a permission or role |

## Platform setup

- iOS / macOS Info.plist: `NSBluetoothAlwaysUsageDescription`, `NSLocalNetworkUsageDescription`, `NSBonjourServices` with
  each hub's mDNS type, `_{mc}._tcp` + `_{mc}._udp` for Multipeer, `NearbyProtocol.BonjourServices(serviceId)` for
  Nearby; clients add `NSAllowsLocalNetworking`.
- Android: BLE permissions, `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE`,
  `usesCleartextTraffic`; Nearby adds its own and needs Google Play services.
- Android 17+: `ACCESS_LOCAL_NETWORK` is a runtime permission. The HTTP transport declares it and requests it (via Shiny's
  `AndroidPlatform` - the app needs `UseShiny()`) before hosting, discovering or connecting; refused, it fails with the
  reason rather than silently finding nothing.

## Upgrading from Shiny.BluetoothLE.Hubs / older UniversalHubs

| Old | New |
|---|---|
| `Shiny.BluetoothLE.Hubs(.Host/.Client)`, `Shiny.UniversalHubs.Host/.Client` | `Shiny.UniversalHubs` + transport packages |
| `using Shiny.BluetoothLE.Hubs;` | `using Shiny.UniversalHubs;` |
| `[BleHubClient]`, `BleHub<T>` | `[UniversalHubContract]`, `UniversalHub<T>` |
| `AddBleHubServer`, `AddHub<T>(characteristic, mdnsType, o => ...)` | `AddUniversalServer(s => s.AddHub<T>("name", h => h.UseBluetoothLE(svc, chr).UseHttp(type)))` |
| `AddBleHubClient<T>`, `AddUniversalHubClient<T>(characteristic, mdnsType, ...)` | `AddUniversalHubClient<T>("name", o => o.UseBluetoothLE(svc, chr).UseHttp(type))` |
| `IBleHubClient<T>`, `IBleHubConnection`, `IBleHubSerializer`, `BleHubException`, `BleHubRemoteException`, `IBleHubMediaChannel`, `BleHubClientStatus` | `IUniversalHubClient<T>`, `IHubConnection`, `IHubSerializer`, `HubException`, `HubRemoteException`, `HubMedia` (returned by a hub method), `HubClientStatus` |
| `HubTransports` flags, `Prefer`/`Allowed` | transport types: `Start<T>()`, `Prefer<T>()`, `Allow<T>()`, `Only<T>()` |
| `HubHostInfo.Ble/.Http/.Multipeer/.Nearby`, `.Rssi`, `HubHostInfo.FromUrl` | `Endpoint<BleHubEndpoint>()`, `IsSeenOver<T>()`, `HttpHubHost.FromUrl` |
| `connection.Ble/.Http/.Multipeer/.Nearby` | `connection.Peripheral()`, `.HttpContext()`, `.MultipeerPeer()`, `.NearbyPeer()` |
| one BLE service UUID for all hubs | per-hub service, `advertise:`, 16/32-bit UUIDs |
| `DynamicHubDefinition(name, characteristic, serviceType)` | `new DynamicHubDefinition(name).UseHttp(type).UseBluetoothLE(chr)` |
| `SBH0xx` | `SUH0xx` |
