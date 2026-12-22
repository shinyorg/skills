# Shiny.UniversalHubs API Reference

Everything is in `namespace Shiny.UniversalHubs` (wire-level types in `Shiny.UniversalHubs.Protocol`).

## Contracts and hubs (`Shiny.UniversalHubs`)

```csharp
[AttributeUsage(AttributeTargets.Interface)]
public sealed class UniversalHubContractAttribute : Attribute { public string? ProxyName { get; set; } }

// members: methods (Task, Task<T>, IAsyncEnumerable<T>, void = one-way), events (Action / Action<T1..T4>, host -> client pushes) and
// client calls - get/set delegate properties returning Task / Task<T>, optional trailing CancellationToken:
//     Func<string, Task<bool>> Confirm { get; set; }   client: client.Hub.Confirm = q => ...;
//                                                     host:   bool ok = await Clients.Caller.Confirm("?");

[AttributeUsage(AttributeTargets.Method | AttributeTargets.Event)]      // void methods and events
public sealed class HubDeliveryAttribute(HubDelivery delivery) : Attribute { public int Key { get; set; } }   // an argument's index
public enum HubDelivery { Reliable, Latest, Unreliable }

[AttributeUsage(AttributeTargets.Interface)]
public sealed class ExportHubContractAttribute : Attribute { public string? Namespace { get; set; } }
// + <UniversalHubsContractsOutputPath>dir</UniversalHubsContractsOutputPath> in the project: each build writes
//   {Namespace}.{Contract}.Contract.g.cs (interface, data types, {Name}ContractJsonContext) there

public abstract class UniversalHub<TContract> where TContract : class
{
    public HubCallerContext Context { get; }
    public IHubCallerClients<HubPush<TContract>> Clients { get; }      // generated extension methods per contract event
    public IGroupManager Groups { get; }
    public HubConnection Connection { get; }

    public virtual Task OnConnectedAsync(HubConnection connection);
    public virtual Task OnDisconnectedAsync(HubConnection connection, HubDisconnect disconnect);
    public virtual Task OnRenamedAsync(string? previousName);          // throw to refuse
}

public sealed class HubCallerContext
{
    public string ConnectionId { get; }
    public HubConnectedClient Client { get; }
    public ClaimsPrincipal? User { get; }                               // signed in by token, else the HTTP login
    public string? UserId { get; }                                      // = Client.UserId
    public IDictionary<string, object> Items { get; }
    public CancellationToken ConnectionAborted { get; }
    public void Abort(string? reason = null);                          // after the current reply
}

public sealed record HubConnection(string Id, IHubTransport? Transport, HubConnectedClient Client)
{
    public IDictionary<string, object> Properties { get; }             // = Client.Items
    public string? UserId { get; }                                     // = Client.UserId
    public IReadOnlyDictionary<string, string> HostProperties { get; } // = Client.HostProperties
    public T? Get<T>() where T : class;                                // transport context by type (HttpContext, ClaimsPrincipal, IPeripheral...)
    public static HubConnection From(HubConnectedClient client);
}

public sealed class HubConnectedClient
{
    public string Id { get; }
    public string? Name { get; }
    public string? AppVersion { get; }
    public string? UserId { get; }                                     // UniversalServerOptions.GetUserId, set once at connect
    public IReadOnlyDictionary<string, string> Properties { get; }     // from the handshake - the client's word
    public IReadOnlyDictionary<string, string> HostProperties { get; } // attached by the host app at accept (AcceptAsync) - trusted, never on the wire
    public int Mtu { get; }                                            // BLE only
    public DateTimeOffset ConnectedAt { get; }
    public ConcurrentDictionary<string, object> Items { get; }
    public T? Get<T>() where T : class;
    public HubDevice? Device { get; }                                  // also Context.Device / connection.Device; null over HTTP and Multipeer unless paired
}

// the device a connection comes from: a paired device's proven id, else the radio's ("ble:{central}", "nearby:{endpoint}")
public sealed record HubDevice(string Id, bool IsPaired, string? RadioId)
{
    public static HubDevice FromRadio(string transport, string id);   // for a custom transport's GetFeature(typeof(HubDevice))
    public bool IsSameAs(HubDevice? other);                           // same proven id, or same radio
}
public sealed record HubDeviceConnection(string Hub, Type? HubType, HubConnectedClient Client);

public interface IHubClients<T>
{
    T All { get; }
    T AllExcept(params IEnumerable<string> excludedConnectionIds);
    T Client(string connectionId);
    T Clients(params IEnumerable<string> connectionIds);
    T Group(string groupName);
    T Groups(params IEnumerable<string> groupNames);
    T GroupExcept(string groupName, params IEnumerable<string> excludedConnectionIds);
    T User(string userId);                                             // every connection of the user, case-sensitive
    T Users(params IEnumerable<string> userIds);
}
// HubPush<TContract>: generated extensions per event (push) and per client call (Task / Task<T>, exactly one recipient)
public interface IHubCallerClients<T> : IHubClients<T> { T Caller { get; } T Others { get; } T OthersInGroup(string groupName); }

public interface IGroupManager
{
    Task AddToGroupAsync(string connectionId, string groupName, CancellationToken cancellationToken = default);
    Task RemoveFromGroupAsync(string connectionId, string groupName, CancellationToken cancellationToken = default);
    IReadOnlyList<string> GetMembers(string groupName);
}

public interface IHubContext<THub> where THub : class
{
    bool IsRunning { get; }
    Task Start(CancellationToken cancellationToken = default);         // on every transport the hub picked
    Task Stop(string? reason = null);
    IGroupManager Groups { get; }
    IReadOnlyList<HubConnectedClient> ConnectedClients { get; }
    event EventHandler<HubConnectedClient>? ClientConnected;
    event EventHandler<HubClientDisconnectedEventArgs>? ClientDisconnected;
    event EventHandler<HubClientRenamedEventArgs>? ClientRenamed;
    Task Disconnect(string connectionId, string? reason = null);
    Task<int> DisconnectUser(string userId, string? reason = null);    // every connection of the user
    Task<int> Disconnect(Func<HubConnectedClient, bool> predicate, string? reason = null);   // every connection it picks, held ones too (revoke a device); default-implemented for other implementations
    event EventHandler<HubMediaChannelEventArgs>? MediaChannelOpened;
    IHubMediaChannel? GetMediaChannel(string connectionId);
    // generated: context.Clients => IHubClients<HubPush<TContract>>
}

public sealed record HubDisconnect(HubDisconnectReason Reason, string? Message = null) { public string Description { get; } }
public enum HubDisconnectReason { ClientDisconnect, ClientTimeout, ServerDisconnect, ServerShutdown, ConnectionFailed, TooSlow, SignInExpired }
```

## Host registration

```csharp
public static IServiceCollection AddUniversalServer(this IServiceCollection services, Action<UniversalServerBuilder> configure);

public sealed class UniversalServerBuilder
{
    public UniversalServerBuilder Configure(Action<UniversalServerOptions> configure);
    public UniversalServerBuilder Protocol(Action<HubProtocolOptions> configure);       // app-wide
    public UniversalServerBuilder AddHub<THub>(string name, Action<UniversalHubBuilder> configure) where THub : class;
    public UniversalServerBuilder AllowDynamicHubs(Action<DynamicHubOptions>? configure = null);
    public UniversalServerBuilder AddTransport<TTransport>() where TTransport : class, IHubTransport;
    public UniversalServerBuilder Accept(Func<HubAcceptContext, CancellationToken, ValueTask<HubAcceptResult>> accept);   // one per server
    public UniversalServerBuilder Accept<TAcceptor>() where TAcceptor : class, IHubAcceptor;                            // from DI
    public UniversalServerBuilder Accept(Func<IServiceProvider, IHubAcceptor> create);
    // transport packages: .BluetoothLE(o => ...), .Http(o => ...), .HttpServer(http => ...), .Multipeer(type, o => ...), .Nearby(id, o => ...)
}

public sealed class UniversalHubBuilder
{
    public string Name { get; }
    public UniversalHubBuilder MaxClients(int? maxClients);                              // default 8, across transports
    public UniversalHubBuilder ValidateClient(Func<HandshakeInfo, string?> validate);
    public UniversalHubBuilder Serializer(IHubSerializer serializer);                    // this hub's, instead of the app's
    public UniversalHubBuilder Serializer<TTransport>(IHubSerializer serializer);        // over one transport
    public UniversalHubBuilder MaxConcurrentCalls(int? max, int waiting = 64);           // default 16 per client; then TooManyCalls
    public UniversalHubBuilder RequirePairing();                                         // refuses devices that aren't paired; needs server.Pairing
    public UniversalHubBuilder RequireUser();                                            // refuses clients nobody is signed in on
    public UniversalHubBuilder Compress<TTransport>(int minSize = 1024) where TTransport : class, IHubTransport;   // default off; one transport, both ways
    public UniversalHubBuilder MaxMessagesPerSecond(int limit);                          // default none; per client
    public UniversalHubBuilder MaxConcurrentStreams(int? max);                           // default 16 per client
    public UniversalHubBuilder CallsInOrder();                                           // one call at a time per client
    public UniversalHubBuilder DetailedErrors(bool enabled = true);                      // development: every exception's message
    public UniversalHubBuilder AllowAnyone();                                            // no warning about an unguarded hub
    public UniversalHubBuilder UseTransport<TTransport>(object? settings = null) where TTransport : class, IHubTransport;
    // transport packages: .UseBluetoothLE(service, characteristic, advertise), .UseHttp(type, allowTunnel, serverSentEvents), .UseHttpSse(type, allowTunnel), .UseMultipeer(), .UseNearby()
}

public class UniversalServerOptions
{
    public string? LocalName { get; set; }
    public string HostId { get; set; }                                   // new Guid per launch unless set; this app's clients leave it out of DiscoverAll
    public TimeSpan ResumeWindow { get; set; } = 30s;                    // zero turns holding off
    public int ResumeBufferSize { get; set; } = 128;
    public Func<HubConnection, string?>? GetUserId { get; set; }        // default: User's name identifier / sub claim, else name; throw to refuse
    public TimeSpan ClientCallTimeout { get; set; } = 30s;              // client calls -> TimeoutException; <= 0 waits while connected
    public TimeSpan AcceptTimeout { get; set; } = 30s;                  // the acceptor's limit, then refused; <= 0 waits
    public TimeSpan HandshakeTimeout { get; set; } = 10s;               // a peer that never hand-shakes is dropped; <= 0 waits
    public int MaxPendingHandshakes { get; set; } = 32;                 // per hub over HTTP and GATT, per transport otherwise
    public Func<UniversalHubFileRequest, bool>? AuthorizeFile { get; set; }
    public HubFileTransferOptions? FileTransfers { get; }
    public UniversalServerOptions EnableFileTransfers(string rootDirectory, Action<HubFileTransferOptions>? configure = null);
    public HubMediaChannelOptions? MediaChannels { get; }
    public UniversalServerOptions EnableMediaChannels(int maxPacketSize = 128 * 1024);
}

public class HubFileTransferOptions(string rootDirectory)
{
    public string RootDirectory { get; }
    public bool AllowUploads { get; set; } = true;
    public bool AllowDownloads { get; set; } = true;
    public bool OverwriteExistingUploads { get; set; } = true;
    public long? MaxUploadSize { get; set; }
}
public sealed record UniversalHubFileRequest(HubTransferDirection Direction, string FileName, long? Size, HubConnectedClient? Client);

// who gets in: called by every transport before a hub session exists
public interface IHubAcceptor
{
    ValueTask<HubAcceptResult> AcceptAsync(HubAcceptContext context, CancellationToken cancellationToken);
}
public sealed record HubAcceptContext(IHubTransport Transport, string RemoteId)
{
    public IHubBinding? Hub { get; init; }                               // null when the transport doesn't know yet (Nearby)
    public string? HubName { get; init; }
    public string? RemoteName { get; init; }
    public IReadOnlyDictionary<string, string>? Properties { get; init; } // the client's handshake properties - BLE only
    public object? Evidence { get; init; }                               // ctx.HttpContext() / .Multipeer() / .Nearby() / .BluetoothLE()
    public T? Get<T>() where T : class;
}
public sealed record HubAcceptResult
{
    public static HubAcceptResult Accepted { get; }
    public static HubAcceptResult Accept(IReadOnlyDictionary<string, string>? hostProperties = null);   // -> HubConnectedClient.HostProperties
    public static HubAcceptResult Reject(string reason);                 // HTTP 403
    public static HubAcceptResult Unauthenticated(string reason);        // HTTP 401
    public bool IsAccepted { get; } public string? Reason { get; } public bool IsUnauthenticated { get; }
    public IReadOnlyDictionary<string, string>? HostProperties { get; }
}
```

## Host at runtime

```csharp
public interface IUniversalHubHost
{
    IReadOnlyList<IHubTransport> Transports { get; }
    IReadOnlyList<IHubTransport> RunningTransports { get; }
    IReadOnlyList<string> ListenUrls { get; }                          // HTTP
    Task<IReadOnlyList<IHubTransport>> Start(CancellationToken cancellationToken = default);
    Task<IReadOnlyList<IHubTransport>> Start(IEnumerable<Type> transports, CancellationToken cancellationToken = default);
    Task Stop(string? reason = null);
    Task Stop(IEnumerable<Type> transports, string? reason = null);
    Task<IReadOnlyList<IHubTransport>> StartHub<THub>(CancellationToken cancellationToken = default) where THub : class;
    Task<IReadOnlyList<IHubTransport>> StartHub<THub>(IEnumerable<Type> transports, CancellationToken cancellationToken = default) where THub : class;
    Task StopHub<THub>(string? reason = null) where THub : class;
    Task StopHub<THub>(IEnumerable<Type> transports, string? reason = null) where THub : class;
    IReadOnlyList<IHubTransport> GetRunningTransports<THub>() where THub : class;
    event EventHandler? RunningChanged;
    Task Rename(string? localName, CancellationToken cancellationToken = default);
    IReadOnlyList<HubDeviceConnection> ConnectionsOf(HubDevice? device); // a device's connections across this host's hubs (internal hubs left out)
    event EventHandler<HubFileTransferredEventArgs>? FileTransferred;
    event EventHandler<HubFileProgressEventArgs>? FileTransferProgress;
    Task<HubAcceptResult> Accept(HubAcceptContext context, CancellationToken cancellationToken = default);   // the app's acceptor, for a custom transport
}

// UniversalHubHostExtensions
host.Start<TTransport>(); host.Stop<TTransport>(reason);
host.StartHub<THub, TTransport>(); host.StopHub<THub, TTransport>(reason);
host.IsRunning<TTransport>(); host.GetTransport<TTransport>();
```

## Signing in

```csharp
// UniversalServerBuilder - one per server
UniversalServerBuilder Authenticate(Func<string, CancellationToken, Task<HubSignIn?>> authenticate);   // a ClaimsPrincipal converts
UniversalServerBuilder Authenticate<TAuthenticator>() where TAuthenticator : class, IHubAuthenticator;
UniversalServerBuilder Authenticate(Func<IServiceProvider, IHubAuthenticator> create);

public interface IHubAuthenticator { ValueTask<HubSignIn?> Authenticate(string token, CancellationToken cancellationToken); }
public sealed record HubSignIn(ClaimsPrincipal User, DateTimeOffset? Expires = null);                  // implicit from ClaimsPrincipal: Expires = exp claim

// UniversalHubClientOptions
UniversalHubClientOptions AccessToken(Func<CancellationToken, Task<string?>> get);
UniversalHubClientOptions AllowUnencryptedToken();

// a client transport of your own: HandshakeInfo.Tokens?.Get(linkIsEncrypted, ct) -> send it as HandshakeInfo.AccessToken (and on a resume)
```

## Permissions and filters

```csharp
[AttributeUsage(Class | Method, AllowMultiple = true)]                      // on hubs, not contracts; read by the generator
public sealed class HubRequiresAttribute : Attribute { HubRequiresAttribute(); HubRequiresAttribute(string permission); string? Role { get; set; } }

// UniversalServerBuilder - one authorizer per server; required once a hub uses a permission
UniversalServerBuilder Authorize(Func<HubFilterContext, string, CancellationToken, ValueTask<bool>> isAllowed);
UniversalServerBuilder Authorize<TAuthorizer>() where TAuthorizer : class, IHubAuthorizer;
UniversalServerBuilder Authorize(Func<IServiceProvider, IHubAuthorizer> create);
public interface IHubAuthorizer { ValueTask<bool> IsAllowed(HubFilterContext context, string permission, CancellationToken cancellationToken); }

// UniversalServerBuilder (every hub) and UniversalHubBuilder (one)
Filter<TFilter>() where TFilter : class, IHubFilter;
Filter(Func<IServiceProvider, IHubFilter> create);
Filter(Func<HubFilterContext, HubFilterDelegate, ValueTask> filter);

public interface IHubFilter { ValueTask Invoke(HubFilterContext context, HubFilterDelegate next); }
public delegate ValueTask HubFilterDelegate(HubFilterContext context);
public sealed class HubFilterContext
{
    string Hub; string Method; bool IsStream; HubConnectedClient Client; ClaimsPrincipal? User; IHubTransport? Transport;
    IServiceProvider Services; CancellationToken CancellationToken;
}

DynamicHubDefinition Requires(string? method, string? permission = null, string? role = null);   // null method = every method
```

## Pairing

```csharp
UniversalServerBuilder Pairing(Action<HubPairingBuilder> configure);        // UniversalServerBuilder, once per server
UniversalHubClientOptions Pairing(Action<HubPairingBuilder> configure);     // UniversalHubClientOptions

public sealed class HubPairingBuilder
{
    HubPairingBuilder Confirm(Func<string, string, CancellationToken, Task<bool>> confirm);   // required: device name, code
    HubPairingBuilder DeviceName(string name);                                                // default: the client's / host's name
    HubPairingBuilder Timeout(TimeSpan timeout);                                              // default 2 minutes
}

public sealed record PairedDevice(string Id, string Name, DateTimeOffset PairedAt);           // connection.Get<PairedDevice>() on the host
public interface IHubPairings                                                                 // in the container
{
    Task<string> GetId(CancellationToken ct = default);                                       // this device's
    Task<IReadOnlyList<PairedDevice>> GetAll(CancellationToken ct = default);
    Task<bool> Forget(string id, CancellationToken ct = default);                             // disconnects it too
}

public interface IHubKeyStore                                                                 // yours, or HubKeyFiles(directory)
{
    ValueTask<byte[]?> Load(string name, CancellationToken cancellationToken);
    ValueTask Save(string name, byte[] value, CancellationToken cancellationToken);
}
public class HubPairingException : HubException;
```

## Transport seams

```csharp
public interface IHubTransport
{
    string DisplayName { get; }
    bool IsSupported { get; }
    bool IsRunning(IHubBinding hub);
    Task Start(IReadOnlyList<IHubBinding> hubs, CancellationToken cancellationToken);
    Task Stop(IReadOnlyList<IHubBinding> hubs, HubDisconnect disconnect);
    Task HostRenamed(CancellationToken cancellationToken) => Task.CompletedTask;
}

public interface IHubBinding
{
    string Key { get; }                    // the hub's name
    string Name { get; }
    Type? HubType { get; }                 // null for a dynamic hub
    IReadOnlySet<Type> Transports { get; }
    IHubEndpoint Endpoint { get; }
    T? GetSettings<T>() where T : class;   // what UseTransport / UseBluetoothLE / UseHttp stored
}

public interface IHubEndpoint
{
    HubDefinition Registration { get; }
    Type ContractType { get; }
    IHubSerializer Serializer { get; }                       // the hub's; a connection may use another
    HubResumeChallenge? ChallengeResume(string resumeToken); // not null: send Nonce, get the signature, Resume(challenge.Answer(signature), ...)
    int? GetCompression(string connectionId);               // compress from this size, null for not at all: HandshakeAck.CompressFrom
    string? GetSerializer(string connectionId);              // the format picked: put it in HandshakeAck.Serializer
    Task<string?> Connect(string connectionId, HandshakeInfo info, IHubPeerChannel channel, CancellationToken cancellationToken);   // null = accepted
    HubMethodKind GetMethodKind(string method);
    Task<HubInvocationResult> Send(string connectionId, string method, ReadOnlyMemory<byte> arguments, CancellationToken cancellationToken);   // a one-way call: send no answer, only Disconnect when AbortRequested
    Task<HubInvocationResult> Invoke(string connectionId, string method, ReadOnlyMemory<byte> arguments, CancellationToken cancellationToken);
    IAsyncEnumerable<byte[]> Stream(string connectionId, string method, ReadOnlyMemory<byte> arguments, CancellationToken cancellationToken);
    HubStreamInvocation StartStream(string connectionId, string method, ReadOnlyMemory<byte> arguments, CancellationToken cancellationToken);   // send Items, the end of stream, then Disconnect when AbortRequested
    void Disconnected(string connectionId, IHubPeerChannel channel, HubDisconnect disconnect);
    string? EnableResume(string connectionId);
    TimeSpan ResumeWindow { get; }
    Task<string?> Resume(string resumeToken, string connectionIdPrefix, IHubPeerChannel channel, Func<string, Task> accepted, CancellationToken cancellationToken);
    Task<string?> Rename(string connectionId, string? name, CancellationToken cancellationToken);
    Task Disconnect(string connectionId, HubDisconnect disconnect);
    HubConnectedClient? FindClient(string connectionId);
    bool MediaChannelOpened(string connectionId, IHubMediaChannel channel);
}

public interface IHubPeerChannel
{
    Task Push(string eventName, byte[] arguments, CancellationToken cancellationToken);
    Task Push(string eventName, byte[] arguments, HubMessageDelivery delivery, CancellationToken cancellationToken);   // default: the one above
    Task Disconnect(HubDisconnect disconnect, CancellationToken cancellationToken);
    Task HostRenamed(string? hostName, CancellationToken cancellationToken) => Task.CompletedTask;
    IHubTransport? Transport => null;                 // what HubConnection.Transport reports
    object? GetFeature(Type type) => null;            // what HubConnection.Get<T>() finds
}

public interface IDynamicHubTransport : IHubTransport
{
    object? CreateSettings(DynamicHubDefinition definition);   // null = don't serve it; throw = refuse it
}

public interface IHubClientTransport
{
    string DisplayName { get; }
    bool IsSupported { get; }
    IObservable<HubHostSighting> Discover(HubClientContext client);
    Task Connect(HubClientContext client, HubHostInfo host, CancellationToken cancellationToken);
}

public sealed class HubClientContext
{
    public string HubName { get; }
    public ILogger? Logger { get; }
    public HubHandshakeOptions ConnectOptions { get; }   // Name, AppVersion, Properties, AutomaticReconnect
    public Task Connect(Func<IHubConnectionTransportEvents, IHubConnectionTransport> createTransport, CancellationToken cancellationToken);
}

public sealed record HubHostSighting(string Name, string? HostId, HubEndpoint? Endpoint);   // Endpoint null = gone
public abstract record HubEndpoint { public virtual int? SignalStrength => null; }   // dBm at discovery, BLE overrides

public interface IHubConnectionTransport          // one connection's link
{
    Task<HandshakeAck> Handshake(HandshakeInfo info, CancellationToken cancellationToken);
    Task<ReadOnlyMemory<byte>> Invoke(string method, byte[] arguments, CancellationToken cancellationToken);
    IAsyncEnumerable<ReadOnlyMemory<byte>> Stream(string method, byte[] arguments, CancellationToken cancellationToken);
    void Send(string method, byte[] arguments, HubMessageDelivery delivery);  // one-way; default: Invoke, answer ignored
    Task Rename(string? name, CancellationToken cancellationToken);
    bool CanTransferFiles { get; }
    Task<HubFileTransferResult> Upload(Stream source, long length, string remoteFileName, IProgress<HubTransferProgress>? progress, CancellationToken cancellationToken);
    Task<HubFileTransferResult> Download(string remoteFileName, Stream destination, IProgress<HubTransferProgress>? progress, CancellationToken cancellationToken);
    Task Close(CancellationToken cancellationToken);
    bool CanOpenMediaChannel { get; }
    Task<IHubMediaChannel> OpenMediaChannel(CancellationToken cancellationToken);
    bool CanPing => false;                                                    // default: no latency
    Task<TimeSpan?> Ping(CancellationToken cancellationToken);                // one round trip; the host's clock, null when it doesn't send one
    Task<int?> ReadSignalStrength(CancellationToken cancellationToken);        // default: null (dBm when the link is a readable radio)
}
public interface IHubConnectionTransportEvents
{
    void Pushed(string eventName, ReadOnlyMemory<byte> arguments);
    void HostRenamed(string? hostName);
    void Closed(HubDisconnect disconnect);
    void Reconnecting(HubDisconnect drop) { }
    void Reconnected() { }
}
```

## Client

```csharp
public static IServiceCollection AddUniversalHubClient<TContract>(this IServiceCollection services, string hubName, Action<UniversalHubClientOptions> configure);

public class UniversalHubClientOptions
{
    public bool AutomaticReconnect { get; set; } = true;
    public TimeSpan? LatencyInterval { get; set; }   // null (default) = measure only on MeasureLatency(); e.g. 2s for a live readout
    public UniversalHubClientOptions UseTransport<TTransport>(Func<IServiceProvider, TTransport> create, Action<IServiceCollection>? services = null) where TTransport : class, IHubClientTransport;
    public UniversalHubClientOptions Priority(params Type[] transports);
    public UniversalHubClientOptions Priority<T1, T2>();  // <T1,T2,T3>, <T1,T2,T3,T4>
    public UniversalHubClientOptions Serializer(IHubSerializer serializer);
    public UniversalHubClientOptions Serializer<TTransport>(IHubSerializer serializer);  // over one client transport
    public UniversalHubClientOptions Protocol(Action<HubProtocolOptions> configure);
    // transport packages: .UseBluetoothLE(service, characteristic, scanFor), .UseHttp(type, h => ...), .UseMultipeer(type, o => ...), .UseNearby(id, o => ...)
}

public interface IHubConnection
{
    HubClientStatus Status { get; }                  // Disconnected, Connecting, Connected, Disconnecting, Reconnecting
    string? HostName { get; }
    string? ClientName { get; }
    event EventHandler<HubStatusChangedEventArgs>? StatusChanged;
    event EventHandler? Connected;
    event EventHandler<HubDisconnect>? Disconnected;
    event EventHandler<string?>? HostRenamed;
    Task Disconnect();
    Task Rename(string? name, CancellationToken cancellationToken = default);
    bool CanTransferFiles { get; }
    Task<HubFileTransferResult> UploadFile(string localFilePath, string? remoteFileName = null, IProgress<HubTransferProgress>? progress = null, CancellationToken cancellationToken = default);
    Task<HubFileTransferResult> UploadStream(Stream source, long length, string remoteFileName, IProgress<HubTransferProgress>? progress = null, CancellationToken cancellationToken = default);
    Task<HubFileTransferResult> DownloadFile(string remoteFileName, string localFilePath, IProgress<HubTransferProgress>? progress = null, CancellationToken cancellationToken = default);
    bool CanOpenMediaChannel { get; }
    Task<IHubMediaChannel> OpenMediaChannel(CancellationToken cancellationToken = default);
    bool CanMeasureLatency { get; }                  // false for hosts before 3.1 and transports without pings
    TimeSpan? Latency { get; }                       // the last round trip, null until measured / while disconnected
    event EventHandler<TimeSpan>? LatencyChanged;
    Task<TimeSpan> MeasureLatency(CancellationToken cancellationToken = default);   // NotSupportedException when !CanMeasureLatency
    Task<int?> ReadSignalStrength(CancellationToken cancellationToken = default);   // dBm over BLE, null elsewhere
}
public interface IHubProxy<out TContract> : IHubConnection { TContract Hub { get; } }

public interface IUniversalHubClient<out TContract> : IHubProxy<TContract> where TContract : class
{
    IReadOnlyList<IHubClientTransport> Transports { get; }          // priority order
    IHubClientTransport? Transport { get; }                         // carrying the connection
    bool IsEnabled(Type transport);
    Task SetEnabled(Type transport, bool enabled);
    event EventHandler? EnabledChanged;
    HubClock Clock { get; }                                         // the host's clock, measured from its first use
    IObservable<HubHostInfo> DiscoverAll();
    IObservable<HubHostInfo> DiscoverAll(IEnumerable<Type> transports);
    Task Connect(HubHostInfo host, HubConnectOptions? options = null, CancellationToken cancellationToken = default);
}
// UniversalHubClientTransportExtensions: client.IsEnabled<T>(), Enable<T>(), Disable<T>(), Solo<T>()

public sealed record HubHostInfo(string Key, string Name, string? HostId)
{
    public IReadOnlyDictionary<Type, HubEndpoint> Endpoints { get; }
    public IReadOnlyList<Type> Transports { get; }                   // priority order; empty = gone
    public TEndpoint? Endpoint<TEndpoint>() where TEndpoint : HubEndpoint;
    public int? SignalStrength { get; }               // the strongest any transport saw (dBm), null when none has one
    public bool IsSeenOver<TTransport>() where TTransport : IHubClientTransport;
}

public sealed record HubConnectOptions(string? Name = null, string? AppVersion = null, Dictionary<string, string>? Properties = null)
{
    public IReadOnlyList<Type> Preferred { get; init; }
    public IReadOnlySet<Type>? Allowed { get; init; }
    public HubConnectOptions Prefer<TTransport>();  public HubConnectOptions Prefer(params IEnumerable<Type> transports);
    public HubConnectOptions Allow<TTransport>();   public HubConnectOptions Allow(params IEnumerable<Type> transports);
    public HubConnectOptions Only<TTransport>();
}
```

```csharp
// several connections to one contract: a new client (own transports, own connection) per Create()
public static IServiceCollection AddUniversalHubClientFactory<TContract>(this IServiceCollection services, string hubName, Action<UniversalHubClientOptions> configure);
public interface IUniversalHubClientFactory<out TContract> where TContract : class
{
    string HubName { get; }
    IUniversalHubClient<TContract> Create();
}
```

## Serializers

```csharp
public interface IHubSerializer
{
    string Name { get; }                       // the format: what the two sides agree on in the handshake
    byte[] Serialize<T>(T value);
    T Deserialize<T>(ReadOnlySpan<byte> data);
    void Serialize<T>(T value, IBufferWriter<byte> output);   // optional: writes without an array in between
}
// Shiny.UniversalHubs.MessagePack - options null = MessagePackSerializerOptions.DefaultAot, RejectTrailingData
public sealed class MessagePackHubSerializer(MessagePackSerializerOptions? options = null) : IHubSerializer   // Name = "msgpack"
public sealed class JsonHubSerializer(ISerializer? serializer = null) : IHubSerializer   // Name = "json"
```

## Files and media

```csharp
public sealed class HubFile : IAsyncDisposable
{
    public static HubFile FromPath(string path, string? contentType = null, IReadOnlyDictionary<string, string>? properties = null);
    public static HubFile FromStream(Stream stream, string name, long? length = null, string? contentType = null, IReadOnlyDictionary<string, string>? properties = null);
    public string Name { get; }          // from a peer: no folder in it, otherwise only their word
    public long? Length { get; }
    public string? ContentType { get; }
    public IReadOnlyDictionary<string, string>? Properties { get; }
    public event EventHandler<HubTransferProgress>? Progress;
    public Task Completion { get; }      // fails when it stopped early
    public Stream OpenRead();            // once
    public Task SaveTo(string path, CancellationToken cancellationToken = default);
}

public enum HubMediaMode { Live, Reliable }
public readonly record struct HubMediaPacket(string? From, ReadOnlyMemory<byte> Data);
public sealed class HubMedia : IAsyncDisposable
{
    public HubMedia(HubMediaMode mode = HubMediaMode.Live, int? maxPacketSize = null);
    public HubMediaMode Mode { get; }
    public int MaxPacketSize { get; }
    public bool IsOpen { get; }
    public event EventHandler? Dropped;
    public Task Completion { get; }      // never fails
    public ValueTask Send(ReadOnlyMemory<byte> packet, CancellationToken cancellationToken = default);
    public IAsyncEnumerable<HubMediaPacket> Receive(CancellationToken cancellationToken = default);   // one reader
    public Task RelayTo(HubMedia other, CancellationToken cancellationToken = default);
}

public interface IHubMediaRooms { HubMediaRoom Get(string name); }   // host, singleton
public sealed class HubMediaRoom
{
    public string Name { get; }
    public IReadOnlyCollection<string> Members { get; }
    public HubMedia Join(string memberId, HubMediaMode mode = HubMediaMode.Live, int? maxPacketSize = null);
}

// UniversalHubBuilder
UniversalHubBuilder Files(long? maxSize);                                       // 100 MB unless set, null = no limit
UniversalHubBuilder Media(int maxPacketSize = 64 * 1024, int maxOpen = 4);

// a transport of your own carries lanes: IHubPeerChannel / IHubConnectionTransport
HubLaneSettings? Lanes { get; }                    // (ChunkSize, Window) - null: no files, media or client streams
ValueTask SendLane(HubLaneMessage message);        // done once the payload may be reused
// and hands arrivals, in order, to IHubEndpoint.LaneReceived / IHubConnectionTransportEvents.LaneReceived
```

Everything below is obsolete (the API before `HubFile` / `HubMedia`), kept for v4:

```csharp
public enum HubTransferDirection { Upload, Download }
public sealed record HubFileTransferResult(HubTransferDirection Direction, string FileName, long BytesTransferred, TimeSpan Elapsed);
public sealed record HubTransferProgress(long BytesPerSecond, long? BytesToTransfer, long BytesTransferred) { public double? Fraction { get; } }
public sealed record HubFileTransferredEventArgs(HubConnectedClient? Client, string PeerIdentifier, HubTransferDirection Direction, string FileName, string LocalFilePath, long BytesTransferred, TimeSpan Elapsed);
public sealed record HubFileProgressEventArgs(HubConnectedClient? Client, string PeerIdentifier, HubTransferDirection Direction, string FileName, HubTransferProgress Progress);

public interface IHubMediaChannel : IAsyncDisposable
{
    string? ConnectionId { get; }
    int MaxPacketSize { get; }
    bool IsOpen { get; }
    ValueTask Send(ReadOnlyMemory<byte> packet, CancellationToken cancellationToken = default);
    IAsyncEnumerable<ReadOnlyMemory<byte>> Receive(CancellationToken cancellationToken = default);   // one reader
    Task Completion { get; }
}
public sealed record HubMediaChannelEventArgs(HubConnectedClient Client, IHubMediaChannel Channel);
```

## Bluetooth LE (`Shiny.UniversalHubs.BluetoothLE`)

```csharp
hub.UseBluetoothLE(string serviceUuid, string characteristicUuid, bool advertise = true);
server.BluetoothLE(Action<BluetoothLETransportOptions> configure);
options.UseBluetoothLE(string serviceUuid, string characteristicUuid, string? scanFor = null);   // client
options.UseBluetoothLE(string serviceUuid, string characteristicUuid, Action<BleClientOptions> configure, string? scanFor = null);
definition.UseBluetoothLE(string characteristicUuid, string? serviceUuid = null, bool advertise = true);   // dynamic hub

public sealed class BluetoothLETransportOptions
{
    public TimeSpan ClientSweepInterval { get; set; } = 10s;
    public bool SecureFileTransfers { get; set; }
    public bool SecureMediaChannels { get; set; }
    public L2CapTransferOptions? FileTransfer { get; set; }
    public string? DynamicServiceUuid { get; set; }
    public bool L2CapLink { get; set; } = true;        // serve the L2CAP link; off by itself with an IBleFileHandler
    public bool SecureL2CapLink { get; set; }
}

public sealed class BleClientOptions
{
    public bool L2CapLink { get; set; } = true;        // use the host's L2CAP link when it serves one; GATT frames otherwise
}
// The L2CAP link: one L2CAP channel per device carries every hub connection to it (the peer-link session - calls, pushes,
// files, media) at L2CAP speed. PSM read from characteristic e9a6f2b1-4c7d-4a35-9b1e-6d2f0c8a5e71 in each hub service.
// Fallback to GATT frames (+ separate file/media PSMs): host before 3.1 or link off, no L2CAP (Android < 29), opt-out.

public sealed class BleHostTransport : IDynamicHubTransport;        // DisplayName "Bluetooth LE"
public sealed class BleClientTransport : IHubClientTransport;
public sealed record BleHubEndpoint(IPeripheral Peripheral, string? Name, int Rssi) : HubEndpoint { public string Id { get; } public override int? SignalStrength => Rssi; }
public interface IBleFileHandler { Task Handle(BleFileRequest request, CancellationToken cancellationToken); }   // take over L2CAP files
connection.Peripheral(); client.Peripheral();                     // Shiny.BluetoothLE.Hosting.IPeripheral
// the acceptor's evidence (asked at each hub handshake, GATT and L2CAP link): Bonded is Android-only (null on Apple);
// Encrypted is true only for an Android L2CAP link with SecureL2CapLink, null otherwise
public sealed record BleAcceptEvidence(string CentralId, IPeripheral? Central, bool L2CapLink, bool? Bonded, bool? Encrypted);   // ctx.BluetoothLE()
```

UUIDs: 128-bit, or 16-bit (`"180D"`) / 32-bit (`"ABCD1234"`) expanded onto `0000xxxx-0000-1000-8000-00805f9b34fb`.
Advertisement budget: 31 bytes = 3 (flags) + per UUID size in use (2 + n × 2 / 4 / 16). Registration throws when every
`advertise: true` service won't fit.

## HTTP (`Shiny.UniversalHubs.Http`)

```csharp
hub.UseHttp(string? mdnsServiceType = null, bool allowTunnel = false, bool serverSentEvents = false);   // WebSocket (+ SSE)
hub.UseHttpSse(string? mdnsServiceType = null, bool allowTunnel = false);                                // SSE + POST only
server.Http(Action<HttpTransportOptions> configure);                 // both HTTP transports share it
server.HttpServer(Action<ShinyHttpServerBuilder> configure);
server.HttpSse();                                                    // SSE for dynamic hubs
options.UseHttp(string? mdnsServiceType = null, Action<HttpClientTransportOptions>? configure = null);      // client, WebSocket
options.UseHttpSse(string? mdnsServiceType = null, Action<HttpClientTransportOptions>? configure = null);   // client, SSE
definition.UseHttp(string? mdnsServiceType = null, bool allowTunnel = false);                               // dynamic hub
definition.UseHttpSse(string? mdnsServiceType = null, bool allowTunnel = false);

public class HttpTransportOptions
{
    public string BasePath { get; set; } = "/hubs";            // WebSocket at {BasePath}/{hub name}
    public bool Advertise { get; set; } = true;                 // mDNS
    public string ServiceType { get; set; } = "_shinyhub._tcp";
    public bool ManageHttpServer { get; set; } = true;
    public bool ExternalServer { get; set; }                    // the app's own HttpServer + AcceptAsync: no server, routes or mDNS here
    public IList<string> DynamicServiceTypes { get; }
    public HttpTransportOptions AllowedOrigins(params IEnumerable<string> origins);   // web pages other than this server's own
    public HttpTransportOptions AllowAnyOrigin();
}
public sealed class HttpClientTransportOptions
{
    public string ServiceType { get; }
    public TimeSpan ConnectTimeout { get; set; } = 6s;
    public TimeSpan RediscoverTimeout { get; set; } = 3s;
    public Func<HttpMessageHandler>? MessageHandlerFactory { get; set; }
    public int MaxMessageSize { get; set; } = 4 MB;            // largest WebSocket message taken from a host
    public bool FallbackToServerSentEvents { get; set; }        // UseHttp: also register SSE, tried after the WebSocket
}
public sealed record HttpHubSettings(string? ServiceType, bool AllowTunnel);
public sealed record HttpSseHubSettings(string? ServiceType, bool AllowTunnel);

public sealed class HttpHostTransport : IDynamicHubTransport       // DisplayName "HTTP", ListenUrls (empty with ExternalServer)
{
    // a hub's WebSocket from a request on the app's own server, after the app's checks: 404 unknown hub, 400 not an upgrade;
    // properties -> HubConnectedClient.HostProperties (ValidateClient sees HandshakeInfo.HostProperties). Lasts as long as the socket.
    // the acceptor runs first (403/401 before the upgrade); properties win over the acceptor's HostProperties on a key clash
    public Task AcceptAsync(HttpContext context, string hubName, IReadOnlyDictionary<string, string>? properties = null, CancellationToken cancellationToken = default);
}
public sealed class HttpClientTransport : IHubClientTransport;
public sealed class HttpSseHostTransport : IDynamicHubTransport;    // DisplayName "HTTP (SSE)"; GET {BasePath}/{hub}/sse, POST/DELETE .../sse/{line}
public sealed class HttpSseClientTransport : IHubClientTransport;
public sealed record HttpHubEndpoint(DiscoveredHttpServer Server) : HubEndpoint;
public static class HttpHubHost { public static HubHostInfo FromUrl(Uri serverUrl, string basePath = "/hubs"); }   // the only way in from Blazor WebAssembly (no mDNS in a browser)
connection.HttpContext();                                         // the WebSocket's (or event stream's) request
acceptContext.HttpContext();                                      // the request that wants in, before its upgrade
connection.Get<ClaimsPrincipal>();                                // its User - the default UserId
```

## Multipeer and Nearby

```csharp
server.Multipeer(string serviceType, Action<MultipeerHostOptions>? configure = null);  hub.UseMultipeer();
options.UseMultipeer(string serviceType, Action<MultipeerClientOptions>? configure = null);
public sealed class MultipeerHostTransport; public sealed class MultipeerClientTransport;
public sealed record MultipeerHubEndpoint(string DisplayName, IReadOnlyDictionary<string, string> Info) : HubEndpoint;
public sealed record MultipeerPeer(string DisplayName);   connection.MultipeerPeer();
// MultipeerHostOptions: DisplayName, VerifyCertificates (decide in MCSession's certificate check), SecurityIdentity ([SecIdentity, SecCertificate...])
// MultipeerClientOptions: InviteTimeout, DisplayName, InvitationContext (bytes for the host's acceptor), SecurityIdentity
public sealed record MultipeerAcceptEvidence(string DisplayName, byte[]? Context, IReadOnlyList<byte[]>? CertificateChain);   // ctx.Multipeer()

server.Nearby(string serviceId, Action<NearbyHostOptions>? configure = null);  hub.UseNearby();
options.UseNearby(string serviceId, Action<NearbyClientOptions>? configure = null);
public sealed class NearbyHostTransport; public sealed class NearbyClientTransport;
public sealed record NearbyHubEndpoint(string EndpointName) : HubEndpoint;
public sealed record NearbyPeer(string EndpointName);     connection.NearbyPeer();
// per device, before its connection is accepted (or its first hub session over one this device made); ctx.Hub is null
public sealed record NearbyAcceptEvidence(string EndpointId, string EndpointName, string? AuthenticationDigits, byte[]? RawAuthenticationToken, bool Incoming);   // ctx.Nearby()
NearbyProtocol.BonjourServices(serviceId);                // for NSBonjourServices
```

## Dynamic hubs

```csharp
public sealed class DynamicHubOptions { public int MaxHubs { get; set; } = 6; }
public sealed class DynamicHubDefinition(string name)
{
    public string Name { get; }
    public int? MaxClients { get; init; } = 8;
    public DynamicHubDefinition With(object transportSettings);
    public T? GetSettings<T>() where T : class;
}
public interface IDynamicHubs
{
    IReadOnlyList<IDynamicHub> Hubs { get; }
    IDynamicHub? Find(string name);
    IDynamicHub Add(DynamicHubDefinition definition, IDynamicHubHandler handler);
    Task Remove(string name, string? reason = null);
}
public interface IDynamicHub
{
    DynamicHubDefinition Definition { get; }
    IReadOnlyList<IHubTransport> RunningTransports { get; }
    Task<IReadOnlyList<IHubTransport>> Start(CancellationToken cancellationToken = default);
    Task<IReadOnlyList<IHubTransport>> Start(IEnumerable<Type> transports, CancellationToken cancellationToken = default);
    Task Stop(string? reason = null);
    IReadOnlyList<HubConnection> Connections { get; }
    IGroupManager Groups { get; }
    IHubClients<DynamicHubPush> Clients { get; }        // .Send(eventName, serializedArguments), .Call(name, serializedArguments) -> serialized answer
    Task Disconnect(string connectionId, string? reason = null);
    Task<int> DisconnectUser(string userId, string? reason = null);
    Task<int> Disconnect(Func<HubConnectedClient, bool> predicate, string? reason = null);
}
public interface IDynamicHubHandler
{
    DynamicHubMethodKind GetMethodKind(string method);  // Invoke, Stream, NotFound
    Task<byte[]?> Invoke(DynamicHubCall call, CancellationToken cancellationToken);
    IAsyncEnumerable<byte[]> Stream(DynamicHubCall call, CancellationToken cancellationToken);
    Task OnConnectedAsync(HubConnection connection);
    Task OnDisconnectedAsync(HubConnection connection, HubDisconnect disconnect);
    Task OnRenamedAsync(HubConnection connection, string? previousName);
}

public static IServiceCollection AddDynamicHubClients(this IServiceCollection services, Action<UniversalHubClientOptions> configure);
public interface IDynamicHubClients { IUniversalHubClient<IDynamicHubCalls> Create(string hubName, Action<UniversalHubClientOptions>? configure = null); }
public interface IDynamicHubCalls
{
    Task<ReadOnlyMemory<byte>> Invoke(string method, IReadOnlyList<ReadOnlyMemory<byte>> arguments, CancellationToken cancellationToken = default);
    IAsyncEnumerable<ReadOnlyMemory<byte>> Stream(string method, IReadOnlyList<ReadOnlyMemory<byte>> arguments, CancellationToken cancellationToken = default);
    event Action<string, IReadOnlyList<ReadOnlyMemory<byte>>>? Pushed;
    Func<string, IReadOnlyList<ReadOnlyMemory<byte>>, CancellationToken, Task<ReadOnlyMemory<byte>>>? CallHandler { get; set; }   // answers client calls
}
```

## Games (`Shiny.UniversalHubs.Games`)

```csharp
public abstract class HubGame<TContract> : UniversalHub<TContract>          // one instance per match
{
    protected GameMatch Match { get; }
    protected int TickRate { get; }
    protected virtual void OnTick(GameTick tick);
    protected virtual void OnStarted();                                     // before the first client's OnConnectedAsync
    protected virtual void OnEnded();                                       // then disposed, if disposable
    protected virtual void OnClientDropped(HubConnection connection);
    protected virtual void OnClientReturned(HubConnection connection);
    protected void EndMatch(string? reason = null);
}
public abstract class HubGame<TContract, TPlayer> : HubGame<TContract> where TPlayer : class
{
    protected TPlayer Player { get; set; }                                  // the caller's; null takes them out, reading it too early stops the call
    protected bool IsPlayer { get; }
    protected IReadOnlyList<TPlayer> Players { get; }                       // dropped ones included
    protected bool IsDropped(TPlayer player);
    protected HubPush<TContract> To(TPlayer player);
    protected void Kick(TPlayer player, string? reason = null);
    protected virtual void OnPlayerDropped(TPlayer player);
    protected virtual void OnPlayerReturned(TPlayer player);
    protected virtual void OnPlayerLeft(TPlayer player);
}
public readonly record struct GameTick(long Number, TimeSpan Delta, TimeSpan Time);
public sealed record GameMatch(string Code, DateTimeOffset StartedAt, int Clients);

// host
UniversalServerBuilder AddGame<TGame>(string name, Action<UniversalHubBuilder> configure);
UniversalHubBuilder TickRate(int ticksPerSecond);                           // 30; 1 to 120
UniversalHubBuilder HoldDroppedPlayers(TimeSpan time);                      // UniversalServerOptions.ResumeWindow unless set
UniversalHubBuilder Matches(int maxMatches, int codeLength = 4);            // MaxClients is then per match
public interface IGameMatches<TGame>                                        // from the container
{
    IReadOnlyList<GameMatch> All { get; }
    Task<T> Run<T>(string code, Func<TGame, T> work);                       // on the match's loop; HubException when there is none
    Task End(string code, string? reason = null);
}

// client
Task<string> CreateMatch<TContract>(this IUniversalHubClient<TContract> client, HubHostInfo host, HubConnectOptions? options = null, CancellationToken ct = default);
Task JoinMatch<TContract>(this IUniversalHubClient<TContract> client, HubHostInfo host, string code, HubConnectOptions? options = null, CancellationToken ct = default);
public sealed class Interpolator<T>(HubClock clock, Func<T, T, double, T> lerp, Func<T, TimeSpan>? time = null)
{
    void Add(T state);
    T? Now { get; }
    TimeSpan Delay { get; set; }                                            // follows the network unless set
    void Clear();
}
public sealed class HubClock                                                // in the core: IUniversalHubClient<T>.Clock
{
    TimeSpan Now { get; }                                                   // comparable with GameTick.Time
    bool IsSynced { get; }
    TimeSpan RoundTrip { get; }
    TimeSpan Jitter { get; }
}
```

## Mesh (`Shiny.UniversalHubs.Mesh`)

```csharp
[AttributeUsage(Interface)] public sealed class MeshContractAttribute : Attribute;
[AttributeUsage(Method)] public sealed class MeshDirectAttribute : Attribute;               // never broadcast
[AttributeUsage(Method)] public sealed class MeshBroadcastAttribute : Attribute { public int MaxHops { get; set; } public bool CatchUp { get; set; } = true; }
// generated per contract: {Name}MeshClient (one node), {Name}MeshExtensions (on MeshAll<T>)

public static UniversalServerBuilder Mesh<TContract, TNode>(this UniversalServerBuilder server, string name, Action<MeshBuilder> configure) where TNode : MeshNode<TContract>;
// adds the link hub (named name), leaves HostId alone, registers IMesh. One mesh per server.

public abstract class MeshNode<TContract>                         // one instance and DI scope per message
{
    public MeshCallerContext Context { get; }
    public IMesh Mesh { get; }
    public TContract Sender { get; }
    public MeshAll<TContract> All { get; }
    public TContract Node(string nodeId);
}
public sealed record MeshCallerContext(string NodeId, int Hops, DateTimeOffset Sent, bool IsBroadcast);

public sealed class MeshBuilder : ITwoWayTransportBuilder         // at least one transport
{
    // from the transport packages, in the order to try them:
    //   UseHttp(string? mdnsServiceType = null, Action<HttpClientTransportOptions>? configure = null)      _{name}._tcp
    //   UseMultipeer(string? serviceType = null, string? displayName = null)                                {name}-mc
    //   UseNearby(string? serviceId = null)                                                                 the app's id
    //   UseBluetoothLE(string? serviceUuid = null, string? characteristicUuid = null)                       v5 UUIDs of the name
    public MeshBuilder Configure(Action<MeshOptions> configure);
    public MeshBuilder Serializer(IHubSerializer serializer);     // the whole mesh's; default the app's IHubSerializer
    public MeshBuilder Identity(MeshIdentity identity);           // default: IHubKeyStore, else a file in the app's data folder
    public MeshBuilder Trust<TTrust>() where TTrust : class, IMeshTrust;
    public MeshBuilder Trust(Func<IServiceProvider, IMeshTrust> create);
    public MeshBuilder Trust(Func<string, ReadOnlyMemory<byte>, CancellationToken, ValueTask<bool>> trust);
}

public interface ITwoWayTransportBuilder                          // in the core, for transports to extend
{
    string Name { get; }
    UniversalServerBuilder Server { get; }
    void AddTransport(Action<UniversalHubBuilder> host, Action<UniversalHubClientOptions> client);
}

public sealed class MeshOptions
{
    public int MaxNeighbors { get; set; } = 4;                    // a full node still takes a node with no links
    public int DefaultTtl { get; set; } = 8;                      // 1-255
    public TimeSpan OrderingWindow { get; set; } = 2s;
    public TimeSpan DeliveryTimeout { get; set; } = 30s;          // calls to one node; with a file or media, since it last moved
    public TimeSpan RetryInterval { get; set; } = 1s;             // doubles, up to 8x
    public int StoreCapacity { get; set; } = 1000;                // broadcasts kept for catch-up
    public TimeSpan StoreLifetime { get; set; } = 1h;
    public TimeSpan RouteLifetime { get; set; } = 2min;
    public TimeSpan TrustLifetime { get; set; } = 5min;
    public int FileChunkSize { get; set; } = 16 KB;               // 1-128 KB
    public int FileWindow { get; set; } = 8;
    public long? MaxFileSize { get; set; } = 100 MB;
    public int MaxMediaPacketSize { get; set; } = 16 KB;
    public int MaxConcurrentCalls { get; set; } = 32;             // ones with files or media are counted apart
    public TimeSpan EncryptionKeyLifetime { get; set; } = 1h;
    public TimeProvider TimeProvider { get; set; } = TimeProvider.System;
}

public interface IMesh
{
    string NodeId { get; }                                         // throws before Start, unless Identity(...) was given
    bool IsRunning { get; }
    Task Start(CancellationToken cancellationToken = default);
    Task Stop();
    MeshAll<T> All<T>() where T : class;                           // the contract's broadcasts
    T Node<T>(string nodeId) where T : class;                      // the contract, on one node, encrypted
    IReadOnlyList<MeshNeighbor> Neighbors { get; }
    event EventHandler? NeighborsChanged;
    IReadOnlyList<MeshNodeInfo> Nodes { get; }                     // heard lately, with the route
}

public interface IMeshTrust { ValueTask<bool> TrustOrigin(string nodeId, ReadOnlyMemory<byte> publicKey, CancellationToken cancellationToken); }

public sealed record MeshNeighbor(string NodeId, bool Dialed, int Neighbors, DateTimeOffset LinkedAt);
public sealed record MeshNodeInfo(string NodeId, string Via, int Hops, DateTimeOffset LastHeard);

public sealed class MeshIdentity : IDisposable          // ECDSA P-256
{
    public string NodeId { get; }                        // 32 hex chars: start of SHA-256 of PublicKey
    public byte[] PublicKey { get; }                     // SubjectPublicKeyInfo
    public static MeshIdentity Create();
    public static MeshIdentity Import(ReadOnlySpan<byte> privateKey);
    public byte[] Export();                              // ECPrivateKey - keep it secret
    public static MeshIdentity LoadOrCreate(string filePath);
    public static Task<MeshIdentity> LoadOrCreate(IHubKeyStore keys, CancellationToken cancellationToken = default);
    public static string NodeIdFor(ReadOnlySpan<byte> publicKey);
}

public class MeshDeliveryException : HubException { public string NodeId { get; } }       // not acked / answered in time
public class MeshRequestException : HubException { public string? RemoteErrorType { get; } }   // the node's method threw, or it has none of that name

public static class MeshProtocol
{
    public const int Version = 1;                        // the mesh wire; a link between versions is refused
    public const string NodeIdProperty = "mesh.node";    // the dialer's claimed node id in the handshake properties
}
```

## Exceptions and protocol

```csharp
public class HubException : Exception;                          // "Host refused: ..." for refusals
public class HubRemoteException : HubException
{
    public string RemoteErrorType { get; }                      // the HubException's class name, or one of these
    public const string NotAllowed; // "HubNotAllowed": [HubRequires], or a filter that didn't go on
    public const string RenameRefused, CallFailed, TooManyCalls; // "HubRenameRefused", "HubCallFailed", "HubTooManyCalls"
}
public static class HubDiagnostics { public const string Name = "Shiny.UniversalHubs"; }   // the Meter and ActivitySource
// shiny.hubs.connections, .call.duration, .call.refused, .push.sent, .message.replaced, .io, .queued, .client.round_trip, .game.tick.duration
public class HubDisconnectedException : HubException { public HubDisconnect? Disconnect { get; } }
public class HubFileTransferNotSupportedException : HubException;
public class HubProtocolOptions { int MaxPayloadSize = 256 KB; TimeSpan ReassemblyTimeout = 30s; TimeSpan RequestTimeout = 30s; int MaxPartialMessages = 16; }

FrameCodec.ProtocolVersion = 2;        // BLE frames
PeerProtocol.Version = 3;              // the session over HTTP, Multipeer, Nearby
UniversalHubProtocol.Version = 3;      // HTTP routes and mDNS TXT keys (proto, hostId, name, path, hubs, sse)
// additive, no version bump: handshake ClientCalls flag; PeerMessageKind ClientCallResult 0x16, ClientCallError 0x17,
// ClientCall 0x32, ClientCallCancel 0x33; FrameKind ClientCallResult 0x17, ClientCallError 0x18, ClientCall 0x32, ClientCallCancel 0x33
```
