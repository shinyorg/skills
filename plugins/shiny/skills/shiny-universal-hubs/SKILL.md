---
name: shiny-universal-hubs
description: Generate code using Shiny.UniversalHubs - SignalR style hubs between nearby devices over any transport (Bluetooth LE, HTTP over WebSockets or Server-Sent Events + POST with mDNS and tunnels, Apple MultipeerConnectivity, Google Nearby Connections, or your own), with a source generated client proxy, typed pushes, client calls (the host awaits a client's answer), users, groups, streaming, contract export, per hub transports, serializers and BLE services, transport priority and runtime enable/disable, resume, file transfers, media channels (live audio/video packet pipes) and dynamic hubs
auto_invoke: true
triggers:
  - universal hubs
  - universalhubs
  - Shiny.UniversalHubs
  - Shiny.UniversalHubs.BluetoothLE
  - Shiny.UniversalHubs.Http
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
  - UserId
  - DisconnectUser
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
  - EnableFileTransfers
  - AuthorizeFile
  - UploadFile
  - DownloadFile
  - HubFileTransferResult
  - HubTransferProgress
  - EnableMediaChannels
  - OpenMediaChannel
  - IHubMediaChannel
  - MediaChannelOpened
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
  - MaxMessageSize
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
| `Shiny.UniversalHubs.BluetoothLE` | `UseBluetoothLE` - GATT characteristics, L2CAP files and media; registers platform BLE stacks |
| `Shiny.UniversalHubs.Http` | `UseHttp` - a WebSocket per hub connection on Shiny.Net.HttpServer, mDNS, tunnels; `UseHttpSse` - the same over Server-Sent Events + POSTs (no WebSockets). Replaces the HttpServer Switchboard |
| `Shiny.UniversalHubs.Multipeer` | `UseMultipeer` - Apple only (iOS, Mac Catalyst, macOS) |
| `Shiny.UniversalHubs.Nearby` | `UseNearby` - Android, iOS, macOS |

Projects that declare contracts or hubs get the generator from the `Shiny.UniversalHubs` package.

## Contract and hub

```csharp
[UniversalHubContract]
public interface IGameHub
{
    Task<bool> Move(int cell);                                   // Task or Task<T>, optional trailing CancellationToken
    IAsyncEnumerable<Score> Scores(CancellationToken ct);        // streaming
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

    public override Task OnConnectedAsync(HubConnection connection) => Task.CompletedTask;
    public override Task OnDisconnectedAsync(HubConnection connection, HubDisconnect disconnect) => Task.CompletedTask;
}
```

- `this.Context` (`HubCallerContext`: `ConnectionId`, `Client`, `Items`, `ConnectionAborted`, `Abort()`), `this.Clients`
  (`All`, `Others`, `Caller`, `Client(id)`, `Group(name)`, ...), `this.Groups`, `this.Connection`.
- Keep state in singletons or `Context.Items` - hub instances don't live between calls.
- Outside a hub: inject `IHubContext<GameHub>` (`Clients`, `Groups`, `ConnectedClients`, `Disconnect`, `Start`, `Stop`,
  `ClientConnected/Disconnected`, `MediaChannelOpened`).
- Method, event and client call names travel on the wire - renaming one breaks deployed clients.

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

- `server.Configure(o => o.GetUserId = c => ...)` runs once per connection (before `OnConnectedAsync`); default = the
  authenticated `ClaimsPrincipal` name (HTTP request user, both HTTP transports), null on BLE/Multipeer/Nearby - derive it
  there from `c.Client.Properties` (handshake properties). Throwing refuses the client.
- `Clients.User(id)`, `Clients.Users(a, b)` (case-sensitive, every transport), `Context.UserId`,
  `HubConnection.UserId`, `HubConnectedClient.UserId`, `IHubContext.DisconnectUser(id, reason)` (returns the count).
- `IHubContext.Disconnect(c => ..., reason)` closes every connection a predicate picks (returns the count).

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
    .Configure(o => { o.LocalName = "Host"; o.EnableFileTransfers(dir); o.EnableMediaChannels(); })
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

### BLE specifics

- Each hub is a characteristic in a service it picks; hubs may share one.
- `UseBluetoothLE(service, characteristic, advertise: true)`. Every advertised service (running or not) must fit one
  31-byte advertisement - registration throws otherwise. One 128-bit UUID fits; two don't. Prefer 16/32-bit UUIDs
  (`"180D"`, `"ABCD1234"`), a shared service, or `advertise: false`.
- A stopped hub's service leaves the advertisement unless another running hub shares it.
- Unadvertised hubs: the client sets `scanFor:` (another advertised service of the host) or uses another transport.
- `server.BluetoothLE(o => ...)`: `ClientSweepInterval`, `SecureFileTransfers`, `SecureMediaChannels`, `FileTransfer`,
  `DynamicServiceUuid`, `L2CapLink`, `SecureL2CapLink`. On plain .NET / macOS AppKit register `IBleManager` /
  `IBleHostingManager` yourself.
- The L2CAP link (3.1+, on by default): every hub client on a device shares ONE L2CAP channel carrying calls, pushes,
  files and media at L2CAP speed; GATT frames are the automatic fallback (old host, no L2CAP, `L2CapLink = false`).
  Client opt-out: `UseBluetoothLE(svc, chr, o => o.L2CapLink = false)`. An `IBleFileHandler` turns the link off.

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
- `client.Transport` is the transport in use; `Status`, `StatusChanged`, `Disconnected`, `Rename`, `UploadFile`,
  `DownloadFile`, `OpenMediaChannel` work on every transport.
- HTTP client options: `UseHttp(type, h => { h.ConnectTimeout; h.RediscoverTimeout; h.MessageHandlerFactory; h.MaxMessageSize; })`.

## Serializers

`IHubSerializer` (`Name`, `Serialize<T>`, `Deserialize<T>`); default `JsonHubSerializer` ("json", Shiny's AOT JSON - add
your `JsonSerializerContext` with `Json.AddContext(...)`). Per hub: `hub.Serializer(x)`; per client: `o.Serializer(x)`.
Names must match or the handshake refuses. Dynamic hubs are JSON.

## Resume, disconnects, files, media

- Dropped links resume as the same connection within `UniversalServerOptions.ResumeWindow` (30 s), missed pushes
  replayed (`ResumeBufferSize` 128). Client status `Reconnecting` meanwhile; `AutomaticReconnect` on the client options.
- `HubDisconnect(Reason, Message)`: `ClientDisconnect`, `ClientTimeout`, `ServerDisconnect`, `ServerShutdown`,
  `ConnectionFailed`.
- Files: `o.EnableFileTransfers(dir, ft => ...)` + `o.AuthorizeFile` (all transports); client `UploadFile`,
  `UploadStream`, `DownloadFile` -> `HubFileTransferResult`, progress `HubTransferProgress`.
- Link quality: `client.MeasureLatency()` / `Latency` / `LatencyChanged` on every transport (or
  `o.LatencyInterval = TimeSpan.FromSeconds(2)` at registration; off by default); `client.ReadSignalStrength()` is dBm
  over BLE, null elsewhere; `host.SignalStrength` at discovery. `CanMeasureLatency` is false for hosts before 3.1.
- Media channels: `o.EnableMediaChannels(maxPacketSize)`; `client.OpenMediaChannel()` -> `IHubMediaChannel`
  (`Send`, `Receive`, `Completion`); host `IHubContext.MediaChannelOpened`.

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
| SUH002 | Unsupported hub method return type (use Task, Task<T>, IAsyncEnumerable<T>) |
| SUH003 | Hub methods can't be overloaded |
| SUH004 | Unsupported hub event (use Action / Action<...>) |
| SUH005 | The hub's contract isn't marked [UniversalHubContract] |
| SUH006 | Unsupported hub method signature |
| SUH007 | A contract declares an indexer or a non-delegate property (only methods, Action events and client calls) |
| SUH008 | Hub contracts can't be generic |
| SUH009 | A contract member name collides with the generated proxy (Hub, OnPush, ...) or is used twice (method, event, client call) |
| SUH010 | Unsupported client call (needs get/set, a delegate returning Task / Task<T>, by-value parameters, token last) |
| SUH011 | (warning) A type left out of an exported contract - the client declares it itself |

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
| `IBleHubClient<T>`, `IBleHubConnection`, `IBleHubSerializer`, `BleHubException`, `BleHubRemoteException`, `IBleHubMediaChannel`, `BleHubClientStatus` | `IUniversalHubClient<T>`, `IHubConnection`, `IHubSerializer`, `HubException`, `HubRemoteException`, `IHubMediaChannel`, `HubClientStatus` |
| `HubTransports` flags, `Prefer`/`Allowed` | transport types: `Start<T>()`, `Prefer<T>()`, `Allow<T>()`, `Only<T>()` |
| `HubHostInfo.Ble/.Http/.Multipeer/.Nearby`, `.Rssi`, `HubHostInfo.FromUrl` | `Endpoint<BleHubEndpoint>()`, `IsSeenOver<T>()`, `HttpHubHost.FromUrl` |
| `connection.Ble/.Http/.Multipeer/.Nearby` | `connection.Peripheral()`, `.HttpContext()`, `.MultipeerPeer()`, `.NearbyPeer()` |
| one BLE service UUID for all hubs | per-hub service, `advertise:`, 16/32-bit UUIDs |
| `DynamicHubDefinition(name, characteristic, serviceType)` | `new DynamicHubDefinition(name).UseHttp(type).UseBluetoothLE(chr)` |
| `SBH0xx` | `SUH0xx` |
