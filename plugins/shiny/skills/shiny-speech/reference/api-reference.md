# API Reference

## Installation

```bash
dotnet add package Shiny.Speech
dotnet add package Shiny.Audio                   # Referenced transitively by Shiny.Speech; add directly for audio-only use
dotnet add package Shiny.Speech.Azure            # Optional: Azure AI Speech
dotnet add package Shiny.Speech.ElevenLabs       # Optional: ElevenLabs STT (Scribe) + TTS
dotnet add package Shiny.Speech.Typecast         # Optional: Typecast TTS (TTS only)
dotnet add package Shiny.Audio.Linux             # Required on Linux: audio capture/playback
dotnet add package Shiny.Speech.Whisper          # Optional: offline on-device STT + file transcription, every OS (STT only)
dotnet add package Shiny.Speech.Parakeet         # Optional: fast offline STT (NVIDIA Parakeet): sherpa-onnx on macOS/Windows/Linux/Android, Core ML on iOS/Mac Catalyst 17+
```

## Namespaces

```csharp
using Shiny;        // AccessState (from Shiny.Core), AddSpeechServices/AddAudio* DI extensions, UseShiny
using Shiny.Speech; // ISpeechToTextService, ITextToSpeechService, VoiceInfo, SpeechRecognition*, TextToSpeechOptions
using Shiny.Audio;  // IAudio, IAudioSource, IAudioPlayer, IAudioPlayback, IAudioMonitor, IAudioDevices, IAudioRecorder,
                    // AudioDevice, AudioLevel, PipeStream, AudioEffectChain + effects, WavWriter/WavReader
```

The audio interfaces live in the standalone `Shiny.Audio` package/namespace. `AccessState` comes from
`Shiny.Core` (namespace `Shiny`) — it is a parent namespace of `Shiny.Audio`/`Shiny.Speech`, so those
resolve it without an extra `using`. DI extension methods (`AddSpeechServices`, `AddAudioServices`,
`AddAudioSource`, `AddAudioPlayer`, …) and `UseShiny()` are in the `Shiny` namespace.

> **Native speech/audio require `.UseShiny()`** (from `Shiny.Hosting.Maui`) so Shiny.Core's
> `AndroidPlatform` is registered — it performs the Android `RECORD_AUDIO` permission request and
> current-activity tracking that `RequestAccess()` relies on.

## AccessState Enum

Permission/availability states from `Shiny.Core` (namespace `Shiny`). The speech/audio services return
`Unknown`, `NotSupported`, `Denied`, `Restricted`, and `Available`; the full enum also defines
`NotSetup` and `Disabled` for other Shiny modules.

```csharp
public enum AccessState
{
    Unknown,        // State has not been determined
    NotSupported,   // Feature is not supported on this platform
    NotSetup,       // Not configured
    Disabled,       // Feature is switched off at the OS level
    Restricted,     // Access is restricted (e.g., parental controls)
    Denied,         // User denied permission
    Available       // Ready to use
}
```

## ISpeechToTextService Interface

Platform-native or cloud-backed speech recognition service. Registered as singleton. Uses a Start/Stop model with events to allow multiple subscribers.

```csharp
public interface ISpeechToTextService
{
    // Whether STT is supported on this platform
    bool IsSupported { get; }

    // Whether speech recognition is currently active
    bool IsListening { get; }

    // True when this service can emit InputLevelChanged while listening
    bool IsInputAnalysisSupported { get; }

    // Request microphone and speech recognition permissions
    Task<AccessState> RequestAccess();

    // Start listening — throws InvalidOperationException if already listening
    Task Start(SpeechRecognitionOptions? options = null);

    // Stop listening — no-op if not listening
    Task Stop();

    // Fires for every recognition result (partial and final)
    event EventHandler<SpeechRecognitionResult> ResultReceived;

    // Fires when a keyword from SpeechRecognitionOptions.Keywords is detected in a final result
    event EventHandler<string> KeywordHeard;

    // Fires on recognition errors
    event EventHandler<SpeechRecognitionError> Error;

    // Fires periodically while listening with the mic level, 0.0 - 1.0 (mic VU meter).
    // Only fires where IsInputAnalysisSupported is true. Raised off the UI thread.
    event EventHandler<double>? InputLevelChanged;
}
```

`IsInputAnalysisSupported` matrix:

| Platform | Native STT | Cloud STT (Azure / OpenAI / ElevenLabs / custom) |
|---|---|---|
| iOS / macOS / Mac Catalyst | ✅ (recognizer input-node tap) | ✅ (forwarded from `IAudioSource`) |
| Android | ✅ (`OnRmsChanged`, normalized from the -2..10 dB scale) | ✅ (forwarded from `IAudioSource`) |
| Windows | ❌ (recognizer owns the mic) | ✅ (forwarded from `IAudioSource`) |
| Browser | ❌ (Web Speech API owns the mic) | ✅ (forwarded from `IAudioSource`) |

### Usage

```csharp
public class MyViewModel(ISpeechToTextService stt)
{
    async Task Listen()
    {
        stt.ResultReceived += (s, result) =>
            Console.WriteLine($"{result.Text} (final: {result.IsFinal})");

        stt.KeywordHeard += (s, keyword) =>
            Console.WriteLine($"Keyword: {keyword}");

        await stt.Start(new SpeechRecognitionOptions
        {
            Keywords = ["Yes", "No"]
        });

        // Later...
        await stt.Stop();
    }
}
```

## SpeechToTextExtensions (Extension Methods)

Convenience extension methods on `ISpeechToTextService` that handle Start/Stop/event wiring automatically.

```csharp
public static class SpeechToTextExtensions
{
    // Listen until silence — starts, waits for first final result, then stops.
    static Task<string?> ListenUntilSilence(
        this ISpeechToTextService service,
        SpeechRecognitionOptions? options = null,
        CancellationToken cancellationToken = default
    );

    // Wake word style — waits for a keyword to be heard,
    // then returns the next final statement after it.
    static Task<string?> StatementAfterKeyword(
        this ISpeechToTextService service,
        string[] keywords,
        SpeechRecognitionOptions? options = null,
        CancellationToken cancellationToken = default
    );

    // Waits until one of the specified keywords is detected.
    // Returns the matched keyword or null on timeout/cancellation.
    static Task<string?> WaitListenForKeywords(
        this ISpeechToTextService service,
        string[] keywords,
        TimeSpan? timeout = null,
        SpeechRecognitionOptions? options = null,
        CancellationToken cancellationToken = default
    );

    // Continuously yields keywords as they are detected.
    static IAsyncEnumerable<string> ListenForKeywords(
        this ISpeechToTextService service,
        string[] keywords,
        SpeechRecognitionOptions? options = null,
        CancellationToken cancellationToken = default
    );
}
```

### Usage

```csharp
// Simple dictation
var text = await stt.ListenUntilSilence();

// Wake word: "Hey Computer, do X" → returns "do X"
var command = await stt.StatementAfterKeyword(["Hey Computer"], cancellationToken: ct);

// Wait for keyword (with timeout)
var answer = await stt.WaitListenForKeywords(["Yes", "No"], timeout: TimeSpan.FromSeconds(30));

// Continuous keyword stream
await foreach (var kw in stt.ListenForKeywords(["Up", "Down", "Left", "Right"], cancellationToken: ct))
    Console.WriteLine($"Direction: {kw}");
```

## ITextToSpeechService Interface

Platform-native or cloud-backed text-to-speech service. Registered as singleton.

```csharp
public interface ITextToSpeechService
{
    // Whether TTS is supported on this platform
    bool IsSupported { get; }

    // Whether speech is currently playing
    bool IsSpeaking { get; }

    // True when this service can emit AudioLevelChanged during playback
    bool IsPlayerAnalysisSupported { get; }

    // Fires periodically while speaking with the current RMS level (0.0 - 1.0).
    // Suitable for driving a VU meter UI.
    event EventHandler<double>? AudioLevelChanged;

    // Get available voices, optionally filtered by culture
    Task<IReadOnlyList<VoiceInfo>> GetVoicesAsync(
        CultureInfo? culture = null,
        CancellationToken cancellationToken = default
    );

    // Speak text with optional configuration
    Task SpeakAsync(
        string text,
        TextToSpeechOptions? options = null,
        CancellationToken cancellationToken = default
    );

    // Stop current speech
    Task StopAsync();
}
```

`IsPlayerAnalysisSupported` matrix:

| Platform | Native TTS | Cloud TTS (Azure / OpenAI / ElevenLabs / custom) |
|---|---|---|
| iOS / macOS / Mac Catalyst | ✅ (AVAudioEngine + player-node tap) | ✅ (AVAudioPlayer metering) |
| Android | ✅ (`OnAudioAvailable` PCM RMS) | ✅ (Visualizer on audio session) |
| Windows | ❌ | ❌ |
| Browser | ❌ | ❌ |

### Usage

```csharp
public class MyViewModel(ITextToSpeechService tts)
{
    await tts.SpeakAsync("Hello!");
    await tts.SpeakAsync("Slow speech", new TextToSpeechOptions { SpeechRate = 0.5f });

    var voices = await tts.GetVoicesAsync(CultureInfo.GetCultureInfo("en-US"));
    await tts.SpeakAsync("With voice", new TextToSpeechOptions { Voice = voices.First() });
}
```

## IAudioSource Interface

Platform-native microphone audio capture. Registered as transient. Implements `IAsyncDisposable`.

```csharp
public interface IAudioSource : IAsyncDisposable
{
    // Optional runtime mic-permission request (Available on platforms without a runtime prompt)
    Task<AccessState> RequestAccess() => Task.FromResult(AccessState.Available);

    // Start capturing raw PCM audio (16kHz, 16-bit, mono). The optional processing argument
    // requests best-effort voice-processing effects (AEC / noise suppression / AGC).
    // Default interface method — forwards to the AudioCaptureOptions overload.
    Task<Stream> StartCaptureAsync(
        AudioProcessingOptions? processing = null,
        CancellationToken cancellationToken = default
    );

    // Same, plus an optional live DSP effect chain. NOTE: the first parameter has no default —
    // an overload callable with no arguments would make StartCaptureAsync(cancellationToken: t)
    // ambiguous. This is the overload platform backends implement.
    Task<Stream> StartCaptureAsync(
        AudioCaptureOptions options,
        CancellationToken cancellationToken = default
    );

    // Stop audio capture
    Task StopCaptureAsync();

    // Fires while capturing with the mic level, 0.0 - 1.0 (mic VU meter). Computed from the
    // captured PCM and throttled to ~20/sec. Supported on every platform — no capability flag.
    // Raised on the capture thread; marshal before binding.
    event EventHandler<double>? InputLevelChanged;
}
```

## AudioLevel (static helper)

The shared dBFS mapping behind every meter in the library (`Shiny.Audio` namespace) — use it when you
consume the raw PCM stream yourself and want a level on the same scale as the events.

```csharp
public static class AudioLevel
{
    public const double NoiseFloorDb = -50.0;              // below this reads as 0.0

    public static double FromRms(double rms);              // linear RMS (0-1) -> meter value
    public static double FromPcm16(ReadOnlySpan<byte> pcm); // 16-bit LE PCM (IAudioSource format)
    public static double FromSamples(ReadOnlySpan<float> samples); // normalized -1..1 floats
}
```

## AudioProcessingOptions Record

Best-effort microphone voice-processing effects (in the `Shiny.Audio` namespace). Any effect a
platform or device can't honor is silently skipped.

```csharp
public record AudioProcessingOptions
{
    // Acoustic echo cancellation — subtracts the device's own speaker/TTS output from the mic
    // signal so it isn't re-captured while the mic is open (barge-in).
    bool EchoCancellation { get; init; }

    // Noise suppression — attenuates steady background noise.
    bool NoiseSuppression { get; init; }

    // Automatic gain control — normalizes capture level.
    bool AutomaticGainControl { get; init; }

    // True when at least one effect is requested.
    bool AnyEnabled { get; }

    static AudioProcessingOptions VoiceChat { get; }  // all three enabled
    static AudioProcessingOptions None { get; }       // raw capture
}
```

Platform mapping: **Apple** → single Voice-Processing I/O unit (any flag enables all three);
**Android** → `AcousticEchoCanceler` / `NoiseSuppressor` / `AutomaticGainControl` (+ `VoiceCommunication`
source when AEC requested); **Windows** → `Communications` capture category (no per-effect control);
**Browser** → `getUserMedia` constraints (WebRTC AEC3). Native on-device `ISpeechToTextService`
manages its own mic and ignores this.

## AudioCaptureOptions Record

Passed to the `StartCaptureAsync(AudioCaptureOptions, …)` overload (`Shiny.Audio` namespace).

```csharp
public record AudioCaptureOptions
{
    AudioProcessingOptions? Processing { get; init; }   // platform AEC/NS/AGC + route preferences
    AudioEffectChain?       Effects    { get; init; }   // live DSP applied before the stream + meter
    AudioDevice?            InputDevice { get; init; }  // a mic from IAudioDevices.GetInputs(); null = system default

    static AudioCaptureOptions None { get; }            // no processing, no effects
}
```

Effects run **before** metering, so `InputLevelChanged` reflects the processed signal.

## IAudioEffect / AudioEffect / AudioEffectChain

Real-time DSP on captured audio. Pure managed, identical on every platform. Effects are
caller-owned mutable objects — assign parameters and toggle `Enabled` from any thread while audio is
flowing; changes apply on the next buffer. Parameters are ramped and bypass is crossfaded, so live
changes are click-free. All parameters are `float`.

```csharp
public interface IAudioEffect
{
    bool Enabled { get; set; }
    void Process(Span<short> samples, int sampleRate);   // in place; sample count never changes
    void Reset();                                        // drop delay lines / filter state
}

public abstract class AudioEffect : IAudioEffect        // base: atomic Enabled + bypass crossfade
{
    protected abstract void ProcessCore(Span<short> samples, int sampleRate);
    protected static short Clip(float sample);
}

public sealed class AudioEffectChain : AudioEffect
{
    AudioEffectChain();
    AudioEffectChain(params IAudioEffect[] effects);

    IReadOnlyList<IAudioEffect> Effects { get; }
    int Count { get; }

    T    Add<T>(T effect) where T : IAudioEffect;   // returns the instance — keep it for live control
    bool Remove(IAudioEffect effect);               // safe while audio is flowing (atomic array swap)
    void Clear();

    void Process(Span<byte> pcm, int sampleRate);   // convenience over raw PCM16 bytes
}
```

### Built-in effects

```csharp
new GainEffect          { Gain = 1f,   GainDb = 0f };                        // 0–32 linear, soft limiter
new NoiseGateEffect     { ThresholdDb = -45f, AttackMs = 5f, ReleaseMs = 150f };
new BiquadFilterEffect  { Type = BiquadFilterType.LowPass, Frequency = 1000f, Q = 0.707f };
BiquadFilterEffect.Telephone();                                              // 1.2 kHz band-pass
new DistortionEffect    { Drive = 8f,  Mix = 1f };                           // Drive 1–50
new RingModEffect       { Frequency = 50f, Mix = 1f };                       // 20–80 Hz = robot
new EchoEffect          { DelayMs = 250f, Feedback = 0.35f, Mix = 0.35f };   // Delay ≤ 2000 ms
new ChorusEffect        { RateHz = 0.8f, DepthMs = 6f, Mix = 0.5f, Feedback = 0f };
new ReverbEffect        { RoomSize = 0.6f, Damping = 0.4f, Mix = 0.35f };    // Freeverb
new PitchShiftEffect    { Semitones = 0f };                                  // ±24; .Ratio is read-only
```

`BiquadFilterType`: `LowPass`, `HighPass`, `BandPass`, `Notch`.

`PitchShiftEffect` is the only one with meaningful latency (~50 ms, `PitchShiftEffect.WindowMs`).

### Presets

```csharp
AudioEffectChain chain = AudioEffectPresets.Create(AudioEffectPreset.Robot);

public enum AudioEffectPreset
{
    Robot, Chipmunk, DeepVoice, Cathedral, Telephone, Megaphone, Ensemble
}
```

⚠️ **Never attach an effect chain to capture that feeds speech recognition or wake-word detection** —
it destroys accuracy.

## IAudioRecorder Interface

Records the mic to WAV (16 kHz mono PCM16). Registered transient by `AddAudioServices()`;
platform-agnostic — built on whatever `IAudioSource` is registered.

```csharp
public interface IAudioRecorder : IAsyncDisposable
{
    Task<AccessState> RequestAccess();
    Task StartAsync(AudioRecordingOptions? options = null, CancellationToken cancellationToken = default);
    Task<AudioRecording?> StopAsync();     // null when nothing was captured

    bool IsRecording { get; }
    TimeSpan Elapsed { get; }

    event EventHandler<double>? InputLevelChanged;   // level of the signal being written
}

public record AudioRecordingOptions
{
    string?                 Path        { get; init; }   // null -> timestamped file in the local app data dir
    AudioRecordMode         Mode        { get; init; } = AudioRecordMode.Wet;
    AudioEffectChain?       Effects     { get; init; }   // ignored when Mode == Dry
    AudioProcessingOptions? Processing  { get; init; }
    TimeSpan?               MaxDuration { get; init; }
    AudioDevice?            InputDevice { get; init; }   // a mic from IAudioDevices.GetInputs(); null = system default
}

public enum AudioRecordMode { Wet, Dry, Both }

public record AudioRecording(
    string Path,          // the processed take (or the raw one when Mode == Dry)
    string? DryPath,      // the raw take — only when Mode == Both
    TimeSpan Duration,
    int SampleRate,
    int Channels,
    long SizeInBytes
);
```

Capture is always started **dry**; the chain runs in the recorder's own drain loop. That is what makes
`Both` possible without splitting the capture stream (`PipeStream` is single-reader).

`AudioRecorder.DefaultDirectory` — `LocalApplicationData/shiny.audio/recordings`.

Output is WAV/PCM16 only; there is no AAC/MP3 encoder.

## AudioEffectProcessor (static)

Applies a chain to audio that already exists — the companion to recording dry.

```csharp
public static class AudioEffectProcessor
{
    // Read a 16-bit PCM WAV, apply the chain, write another WAV. Returns the duration written.
    static TimeSpan ProcessFile(string inputPath, string outputPath, AudioEffectChain effects);

    // In place over samples already in memory.
    static void Process(Span<short> samples, AudioEffectChain effects, int sampleRate = 16000);
}
```

## WavWriter / WavReader

Streaming RIFF/WAVE PCM I/O (`Shiny.Audio` namespace).

```csharp
public sealed class WavWriter : IDisposable, IAsyncDisposable
{
    const int HeaderSize = 44;

    WavWriter(Stream output, int sampleRate = 16000, int channels = 1,
              int bitsPerSample = 16, bool leaveOpen = false);

    int SampleRate { get; } int Channels { get; } int BitsPerSample { get; }
    long DataLength { get; } TimeSpan Duration { get; }

    void Write(ReadOnlySpan<byte> pcm);
    void Write(ReadOnlySpan<short> samples);   // 16-bit only
    void Finish();                             // patches RIFF/data sizes; automatic on dispose

    static byte[] CreateFile(ReadOnlySpan<byte> pcm, int sampleRate = 16000,
                             int channels = 1, int bitsPerSample = 16);
    static void WriteHeader(Span<byte> dest, int sampleRate, int channels,
                            int bitsPerSample, int dataSize);
}

public sealed class WavReader : IDisposable, IAsyncDisposable
{
    WavReader(Stream input, bool leaveOpen = false);
    static WavReader Open(string path);

    int SampleRate { get; } int Channels { get; } int BitsPerSample { get; }
    long DataLength { get; } TimeSpan Duration { get; }

    int Read(Span<byte> buffer);          // 0 at end of data
    int ReadSamples(Span<short> samples); // 16-bit only; returns sample count
}
```

The writer streams (header sizes are patched on close), so long recordings never sit in memory.
The reader walks the RIFF chunk list, so `LIST`/`fact` chunks are handled; non-PCM formats throw
`NotSupportedException`.

## IAudioPlayer Interface

Platform-native audio playback. Registered as singleton. Implements `IAsyncDisposable`.
**Clips play concurrently** — starting one does not stop the others.

```csharp
public interface IAudioPlayer : IAsyncDisposable
{
    // Start audio (e.g. MP3) from a stream; returns as soon as it is playing.
    Task<IAudioPlayback> StartAsync(Stream audioStream, CancellationToken cancellationToken = default);

    // Start from a remote http/https URL or a local file path — the platform resolves the
    // source natively (no platform-specific file URI needed). Remote sources stream on
    // Android/Windows/Browser and are buffered on Apple.
    Task<IAudioPlayback> StartAsync(string source, CancellationToken cancellationToken = default);

    // StartAsync + await the handle's Completion. Waits for THIS clip; anything else keeps playing.
    Task PlayAsync(Stream audioStream, CancellationToken cancellationToken = default);
    Task PlayAsync(string source, CancellationToken cancellationToken = default);

    // Everything currently playing, oldest first
    IReadOnlyList<IAudioPlayback> Active { get; }

    // Stop EVERY clip this player started
    Task StopAsync();

    // Whether at least one clip is currently playing
    bool IsPlaying { get; }

    // True when this player can emit AudioLevelChanged during playback
    bool IsPlayerAnalysisSupported { get; }

    // Fires periodically during playback with the current RMS level (0.0 - 1.0).
    // One stream per player: while clips overlap it reports the loudest of them.
    event EventHandler<double>? AudioLevelChanged;

    // True when SETTING Volume is supported (Android, Windows, macOS*, Browser);
    // false on iOS / Mac Catalyst. Reading Volume works everywhere. Always guard a set with this.
    bool IsVolumeControlSupported { get; }

    // Device media volume, 0.0-1.0 (app media-element volume in the browser).
    // Getter works on all platforms. Setter throws NotSupportedException on iOS / Mac Catalyst.
    float Volume { get; set; }

    // Raised when the volume changes: hardware buttons, the OS volume UI, or a successful set.
    event EventHandler<float>? VolumeChanged;
}
```

### IAudioPlayback (one clip)

`StartAsync` hands back a handle for the clip it started. Stopping it leaves everything else playing.

```csharp
public interface IAudioPlayback : IAsyncDisposable
{
    Guid    Id        { get; }   // identifies this clip among IAudioPlayer.Active
    string? Source    { get; }   // the URL / file path, or null when started from a Stream
    bool    IsPlaying { get; }   // false once it ends, stops, or is cancelled
    Task    Completion { get; }  // completes at the end / on stop / on cancel; faults on a platform error

    Task StopAsync();            // stops THIS clip only; safe to call repeatedly
}
```

```csharp
var music = await player.StartAsync("https://example.com/theme.mp3");
await player.PlayAsync(chimeStream);    // overlaps the music, waits for the chime only

await music.StopAsync();                // music stops, everything else keeps playing
await player.StopAsync();               // stops the lot
```

- A `CancellationToken` passed to `StartAsync`/`PlayAsync` stops **that clip only** and completes it
  normally — `Completion` does not throw `OperationCanceledException`.
- For the old "one clip at a time" behavior, `await player.StopAsync()` before playing.
- Disposing a handle stops its clip; `PlayAsync` disposes the one it created.

### Volume

`Volume` is the **system media volume** (0.0-1.0) on device platforms — the level the hardware buttons
control, independent of any per-request TTS `Volume`. Reading works everywhere an `IAudioPlayer`
exists; **setting is platform-limited — always guard with `IsVolumeControlSupported`**:

```csharp
var level = player.Volume;                 // read anywhere

if (player.IsVolumeControlSupported)       // iOS / Mac Catalyst setter throws NotSupportedException
    player.Volume = 0.5f;

player.VolumeChanged += (_, v) => { /* new volume 0.0-1.0 */ };
```

| Platform | Read | Set | `VolumeChanged` | Backing API |
|---|---|---|---|---|
| Android | ✅ | ✅ | system settings observer | `AudioManager` `STREAM_MUSIC` (integer-stepped → set value is quantized) |
| Windows | ✅ | ✅ | endpoint callback | WASAPI `IAudioEndpointVolume` on the default render endpoint |
| macOS | ✅ | ✅* | CoreAudio property listener | HAL virtual main volume of the default output device |
| iOS / Mac Catalyst | ✅ | ❌ | KVO on `outputVolume` | `AVAudioSession.OutputVolume` (read-only; no supported set API) |
| Browser (WASM) | ✅ | ✅ | echoed on set | `HTMLAudioElement.volume` (app-local, **not** the OS volume; persists across plays) |

\* macOS reports `IsVolumeControlSupported = false` when the current default output device has no
settable virtual main volume (e.g. some HDMI / aggregate devices).

Marshal `VolumeChanged` to the UI thread before mutating bound properties — it fires from the audio /
observer thread.

## IAudio Interface (facade)

One-stop discovery entry point over the focused audio services. Registered as singleton by
`AddAudioServices()`. Each member resolves the underlying service on demand, preserving lifetimes.
`Monitor`/`Devices` throw `PlatformNotSupportedException` on platforms without an implementation
(Windows/Browser).

```csharp
public interface IAudio
{
    IAudioPlayer  Player  { get; }   // singleton
    IAudioSource  Source  { get; }   // fresh transient per access
    IAudioMonitor Monitor { get; }   // iOS/Mac Catalyst + Android
    IAudioDevices Devices { get; }   // iOS/Mac Catalyst, macOS, Android, Windows, Linux (AddLinuxAudio)
    IAudioRecorder Recorder { get; } // fresh transient per access; every platform
    IAudioDuplex  Duplex  { get; }   // iOS, Mac Catalyst, macOS, Android
}
```

## IAudioDuplex Interface

Full-duplex voice for calls: echo-cancelled mic capture plus live PCM playback on one voice-processing
session. Registered as singleton by `AddAudioServices()` / `AddAudioDuplex()` on iOS, Mac Catalyst,
macOS and Android (not Windows, Linux, Browser). One session at a time.

```csharp
public interface IAudioDuplex
{
    Task<AccessState> RequestAccess();
    // Throws InvalidOperationException if a session is running; ArgumentException for invalid options.
    Task<IAudioDuplexSession> StartAsync(AudioDuplexOptions? options = null, CancellationToken cancellationToken = default);
}

public interface IAudioDuplexSession : IAsyncDisposable   // DisposeAsync == StopAsync
{
    int SampleRate { get; }                                 // 8000 or 16000, both directions
    ChannelReader<ReadOnlyMemory<byte>> Captured { get; }   // PCM16 mono LE, one FrameDuration frame per item;
                                                            // bounded ~1 s, drop-oldest; completes on stop
    void Play(ReadOnlySpan<byte> pcm16);                    // thread-safe, non-blocking, any length; jitter-buffered
    TimeSpan Buffered { get; }                              // queued playback not yet handed to the output
    bool Speakerphone { get; set; }                         // live; headset wins; no-op on macOS
    AudioDevice? InputDevice { get; set; }                  // live mic switch; null = system default; an output throws
                                                            // ArgumentException; unavailable -> default and reads null.
                                                            // A headset mic routes the call to that headset (iOS/Android);
                                                            // the built-in mic takes it off a headset per Speakerphone
    event EventHandler? InputDeviceChanged;                 // the chosen mic went away: back on the default, InputDevice == null;
                                                            // not raised for your own sets; platform thread
    event EventHandler<double>? InputLevelChanged;          // 0.0 - 1.0, capture thread, ~20/s
    Task StopAsync();                                       // idempotent; restores session/mode/routing
}

public record AudioDuplexOptions
{
    public int SampleRate { get; init; } = 16000;                                    // 8000 or 16000
    public AudioProcessingOptions? Processing { get; init; } = AudioProcessingOptions.VoiceChat;
    public bool Speakerphone { get; init; } = true;
    public AudioDevice? InputDevice { get; init; }                                   // from IAudioDevices.GetInputs(); null = default; must be an input
    public TimeSpan FrameDuration { get; init; } = TimeSpan.FromMilliseconds(20);    // whole ms, 10-100
    public TimeSpan PlaybackLatency { get; init; } = TimeSpan.FromMilliseconds(60);  // prime / re-prime target, >= 0
    public TimeSpan MaxPlaybackLatency { get; init; } = TimeSpan.FromMilliseconds(200); // > PlaybackLatency; overflow drops oldest back to PlaybackLatency
}
```

## IAudioMonitor Interface

Live mic-to-output passthrough (PA). Registered as singleton (iOS/Mac Catalyst + Android). Implements
`IAsyncDisposable`.

```csharp
public interface IAudioMonitor : IAsyncDisposable
{
    Task<AccessState> RequestAccess();
    Task Start(AudioMonitorOptions? options = null, CancellationToken cancellationToken = default);
    Task Stop();
    bool IsMonitoring { get; }
    double Gain { get; set; }                         // 0.0 - 1.0, adjustable live
    Task SetInputDevice(AudioDevice? device);         // null = OS default
    Task SetOutputDevice(AudioDevice? device);        // best-effort (iOS: speaker override only)
    event EventHandler<double>? InputLevelChanged;    // 0.0 - 1.0 VU signal
}

public record AudioMonitorOptions
{
    public AudioProcessingOptions? Processing { get; init; }  // AEC/NS/AGC (feedback defense)
    public double Gain { get; init; } = 1.0;
    public AudioDevice? InputDevice { get; init; }
    public AudioDevice? OutputDevice { get; init; }
}
```

## IAudioDevices Interface

Audio route enumeration and current-route reporting. Registered as singleton on iOS/Mac Catalyst,
macOS, Android and Windows (`AddAudioDevices`), and on Linux by `AddLinuxAudio()`. An input from
`GetInputs()` selects the microphone for capture and recording through
`AudioCaptureOptions.InputDevice` / `AudioRecordingOptions.InputDevice` (macOS, Windows, Linux; the
preferred input on iOS/Mac Catalyst); a live monitor switches with `IAudioMonitor.SetInputDevice`.
`CurrentInput` is the system default input.

```csharp
public interface IAudioDevices
{
    IReadOnlyList<AudioDevice> GetInputs();
    IReadOnlyList<AudioDevice> GetOutputs();
    AudioDevice? CurrentInput { get; }
    AudioDevice? CurrentOutput { get; }
    Task ShowOutputPicker();          // OS route picker where available; no-op otherwise
    event EventHandler? Changed;      // fires on route add/remove/switch
}

public enum AudioDeviceIo { Input, Output }

public enum AudioDeviceType
{
    Unknown, BuiltInMic, BuiltInSpeaker, BuiltInReceiver, WiredHeadset, WiredHeadphones,
    Bluetooth, BluetoothA2dp, Usb, CarAudio, Hdmi, AirPlay
}

public record AudioDevice(string Id, string Name, AudioDeviceIo Io, AudioDeviceType Type, bool IsCurrent);

// Route classification — each also exists as an extension on AudioDeviceType itself.
public static class AudioDeviceExtensions
{
    public static bool IsWired(this AudioDevice device);        // WiredHeadphones | WiredHeadset | Usb
    public static bool IsBluetooth(this AudioDevice device);    // Bluetooth (HFP/SCO) | BluetoothA2dp
    public static bool IsBuiltIn(this AudioDevice device);      // BuiltInMic | BuiltInSpeaker | BuiltInReceiver
    public static bool IsHeadphones(this AudioDevice device);   // wired or BT headphones/headsets
    public static bool HasMicrophone(this AudioDevice device);  // WiredHeadset | Bluetooth
}
```

Wired routes: `WiredHeadphones` = output only, `WiredHeadset` = output **plus** mic. `IsWired()`
deliberately includes `Usb` because USB-C is the wired option on jack-less handsets (Android reports
`UsbHeadset`/`UsbDevice`, iOS reports `PortUsbAudio` — neither surfaces as a `Wired*` type); the
trade-off is that a USB DAC/interface also matches. `HasMicrophone()` excludes `Usb` because neither
platform reveals mic presence from the output device alone — check `GetInputs()` for a `Usb` entry.

## SpeechRecognitionResult Record

```csharp
public record SpeechRecognitionResult(
    string Text,           // Recognized speech text
    bool IsFinal,          // Whether this is the final result for a segment
    float? Confidence      // Optional confidence score (0.0 to 1.0)
);
```

## SpeechRecognitionError Record

```csharp
public record SpeechRecognitionError(
    string Message,            // Error description
    Exception? Exception       // Optional underlying exception
);
```

## SpeechRecognitionOptions Record

```csharp
public record SpeechRecognitionOptions
{
    // Language/culture for recognition (null = device default)
    CultureInfo? Culture { get; init; }

    // Timeout for silence detection (default: 2 seconds)
    TimeSpan SilenceTimeout { get; init; } = TimeSpan.FromSeconds(2);

    // Request on-device recognition: no network round trip, no session length cap.
    // Best-effort — iOS sets RequiresOnDeviceRecognition when the locale supports it;
    // Android uses the on-device recognizer (API 31+) when one is installed, else the
    // system recognizer with the offline hint. Falls back silently, never throws.
    bool PreferOnDevice { get; init; }

    // Keywords for keyword detection (null = no keyword detection)
    // When set, KeywordHeard event fires on case-insensitive whole-word matches
    string[]? Keywords { get; init; }

    // Voice-processing effects on the audio the recognizer hears. Enable EchoCancellation
    // to stop TTS bleeding into the mic. Honored by the cloud providers (they capture via
    // IAudioSource) AND the native Apple recognizer (it owns its AVAudioEngine); on those
    // paths null means the full VoiceChat chain, not raw — pass Analysis to opt out.
    // IGNORED ON ANDROID (logs a warning): the platform SpeechRecognizer is a separate
    // process that opens the mic itself and exposes no voice-processing controls.
    AudioProcessingOptions? AudioProcessing { get; init; }
}
```

## SpeechRetryPolicy

Backoff used by the native recognizers when a continuous session hits a recoverable platform error.
Sessions re-arm instead of dying quietly; the caller sees the failure through
`ISpeechToTextService.Error` either way.

```csharp
public static class SpeechRetryPolicy
{
    // Consecutive recoverable failures tolerated before the session stops itself
    const int MaxConsecutiveFailures = 5;

    // 0 for a healthy session, then 250ms / 500ms / 1s / 2s / 4s (held at the ceiling)
    static TimeSpan GetBackoff(int consecutiveFailures);

    static bool ShouldGiveUp(int consecutiveFailures);
}
```

Any successful result resets the count. Errors that retrying cannot fix (missing permission,
unsupported language) stop the session immediately rather than backing off.

## TextToSpeechOptions Record

```csharp
public record TextToSpeechOptions
{
    // Language/culture for synthesis (null = device default)
    CultureInfo? Culture { get; init; }

    // Specific voice to use (null = platform default)
    VoiceInfo? Voice { get; init; }

    // Speech rate multiplier (default: 1.0)
    float SpeechRate { get; init; } = 1.0f;

    // Pitch adjustment (default: 1.0)
    float Pitch { get; init; } = 1.0f;

    // Volume level (default: 1.0)
    float Volume { get; init; } = 1.0f;

    // Portable emotional direction; each provider projects it onto what it supports
    SpeechTone? Tone { get; init; }

    // What to do with bracketed annotations like [excited] in the text
    SpeechAnnotationHandling AnnotationHandling { get; init; } = SpeechAnnotationHandling.Auto;
}
```

## VoiceInfo Record

```csharp
public record VoiceInfo(
    string Id,             // Platform-specific voice identifier
    string Name,           // Human-readable voice name
    CultureInfo Culture    // Associated language/culture
);
```

## Cloud Provider Interfaces

### ISpeechToTextProvider

Pluggable interface for cloud STT backends. Implement to add custom providers. The `CloudSpeechToText` wrapper consumes this internally and raises events on `ISpeechToTextService`.

```csharp
public interface ISpeechToTextProvider
{
    IAsyncEnumerable<SpeechRecognitionResult> RecognizeAsync(
        Stream audioStream,
        SpeechRecognitionOptions? options = null,
        CancellationToken cancellationToken = default
    );

    // Non-fatal errors during continuous recognition (e.g. transient network failure
    // between chunked requests). CloudSpeechToText subscribes and forwards to its own
    // ISpeechToTextService.Error event — implementers raise this instead of throwing
    // out of the IAsyncEnumerable when they want the session to keep running.
    event EventHandler<SpeechRecognitionError>? Error;
}
```

### ITextToSpeechProvider

Pluggable interface for cloud TTS backends. Implement to add custom providers.

```csharp
public interface ITextToSpeechProvider
{
    // What this provider can do with a SpeechTone and with inline annotations.
    // Defaults to SpeechToneCapabilities.None — override to opt in.
    SpeechToneCapabilities ToneCapabilities => SpeechToneCapabilities.None;

    Task<IReadOnlyList<VoiceInfo>> GetVoicesAsync(
        CultureInfo? culture = null,
        CancellationToken cancellationToken = default
    );

    Task<Stream> SynthesizeAsync(
        string text,
        TextToSpeechOptions? options = null,
        CancellationToken cancellationToken = default
    );
}
```

Inside `SynthesizeAsync`, call `SpeechAnnotations.Resolve` to get the text and tone to actually use —
it applies the caller's `AnnotationHandling`, promotes inline tags to a tone, and strips them when
`ToneCapabilities` says the provider can't perform them:

```csharp
var resolved = SpeechAnnotations.Resolve(text, options, this.ToneCapabilities);
// resolved.Text — send this to your API
// resolved.Tone — null when there's no direction to apply
```

### SpeechTone / SpeechEmotion / SpeechToneCapabilities

```csharp
public record SpeechTone
{
    public SpeechEmotion Emotion { get; init; } = SpeechEmotion.Neutral;
    public float Intensity { get; init; } = 1.0f;   // 0.0-2.0, 1.0 = provider default
    public string? Instructions { get; init; }      // free-text direction (OpenAI)
}

public enum SpeechEmotion
{
    Neutral, Happy, Excited, Sad, Angry, Fearful,
    Calm, Whispering, Shouting, Friendly, Serious, Sarcastic
}

[Flags]
public enum SpeechToneCapabilities
{
    None = 0,
    InlineAnnotations = 1,  // bracketed tags survive in the text (ElevenLabs eleven_v3)
    Emotion = 2,            // Emotion maps to a native field
    Intensity = 4,          // Intensity maps to a native field
    Instructions = 8        // Instructions delivered as natural language
}

public enum SpeechAnnotationHandling { Auto, Preserve, Strip }
```

### SpeechAnnotations

```csharp
public static class SpeechAnnotations
{
    // Applies AnnotationHandling, promotes the first emotion tag to a tone, and keeps or
    // strips tags according to capabilities.
    static ResolvedSpeech Resolve(string text, TextToSpeechOptions? options, SpeechToneCapabilities capabilities);

    static string Strip(string text);                  // remove tags and the whitespace they leave
    static IReadOnlyList<string> Extract(string text); // tag contents, in order, without brackets
    static SpeechEmotion? ToEmotion(string annotation);// null for beats like "laughs"
    static string? ToAnnotation(SpeechEmotion emotion);// null for Neutral
}

public record ResolvedSpeech(string Text, SpeechTone? Tone);
```

Tags are recognized by shape — up to three alphabetic words in square brackets — not by a fixed
vocabulary, so `[1]`, `[a, b]` and long bracketed prose are left alone.

## Browser/WebAssembly Implementations

When running in a Blazor WebAssembly app, `AddSpeechServices()` auto-detects the browser via `OperatingSystem.IsBrowser()` and registers these implementations:

- **`BrowserSpeechToTextService`** — Uses the Web Speech API `SpeechRecognition` interface via `[JSImport]`/`[JSExport]` interop. Raises `ResultReceived`, `KeywordHeard`, and `Error` events.
- **`BrowserTextToSpeechService`** — Uses the Web Speech API `SpeechSynthesis` interface via `[JSImport]`/`[JSExport]` interop
- **`BrowserAudioPlayer`** — Converts streams to base64 data URLs and plays via HTML5 `Audio` element
- **`BrowserAudioSource`** — Captures raw PCM (16 kHz, 16-bit, mono) via the Web Audio API (`getUserMedia` + `ScriptProcessorNode`); honors `AudioProcessingOptions` through `getUserMedia` constraints

All browser implementations are annotated with `[SupportedOSPlatform("browser")]`.

The JS interop module (`shiny-audio.js`) ships as a static web asset inside the **`Shiny.Audio`** package (`_content/Shiny.Audio/shiny-audio.js`) and is imported on demand via `JSHost.ImportAsync`. **No `<script>` tag and no manual `wwwroot` copy are needed** — referencing the NuGet package is sufficient.

## DI Extension Methods

### Core Services (Shiny.Speech)

```csharp
public static class SpeechServiceCollectionExtensions
{
    // Register all core services (STT, TTS, AudioSource, AudioPlayer)
    // On Browser/WASM: auto-detected via OperatingSystem.IsBrowser()
    IServiceCollection AddSpeechServices(this IServiceCollection services);

    // Register ISpeechToTextService with platform-specific implementation
    // On Browser: registers BrowserSpeechToTextService
    IServiceCollection AddSpeechToText(this IServiceCollection services);

    // Register ITextToSpeechService with platform-specific implementation
    // On Browser: registers BrowserTextToSpeechService
    IServiceCollection AddTextToSpeech(this IServiceCollection services);

    // Register IAudioSource (transient)
    // On Browser: throws PlatformNotSupportedException
    IServiceCollection AddAudioSource(this IServiceCollection services);

    // Register IAudioPlayer (singleton)
    // On Browser: registers BrowserAudioPlayer
    IServiceCollection AddAudioPlayer(this IServiceCollection services);
}

// From Shiny.Audio (Shiny namespace). AddSpeechServices() calls AddAudioSource()/AddAudioPlayer()
// but NOT the monitor/devices — use AddAudioServices() to get the full set + the IAudio facade.
public static class AudioServiceCollectionExtensions
{
    // Registers IAudioSource + IAudioPlayer + IAudioMonitor + IAudioDevices + IAudioRecorder + IAudioDuplex + IAudio
    IServiceCollection AddAudioServices(this IServiceCollection services);

    IServiceCollection AddAudioMonitor(this IServiceCollection services);  // IAudioMonitor (iOS/MacCat + Android)
    IServiceCollection AddAudioDevices(this IServiceCollection services);  // IAudioDevices (iOS/MacCat, macOS, Android, Windows)
    IServiceCollection AddAudioRecorder(this IServiceCollection services); // IAudioRecorder (all platforms, transient)
    IServiceCollection AddAudioDuplex(this IServiceCollection services);   // IAudioDuplex (iOS, MacCat, macOS, Android; singleton)
}
```

### Cloud Services (Shiny.Speech.Cloud)

```csharp
public static class SpeechCloudServiceCollectionExtensions
{
    // Register a cloud STT provider (replaces platform-native ISpeechToTextService)
    IServiceCollection AddCloudSpeechToText<TProvider>(this IServiceCollection services)
        where TProvider : class, ISpeechToTextProvider;

    IServiceCollection AddCloudSpeechToText(this IServiceCollection services, ISpeechToTextProvider provider);

    // Register a cloud TTS provider (replaces platform-native ITextToSpeechService)
    IServiceCollection AddCloudTextToSpeech<TProvider>(this IServiceCollection services)
        where TProvider : class, ITextToSpeechProvider;

    IServiceCollection AddCloudTextToSpeech(this IServiceCollection services, ITextToSpeechProvider provider);
}
```

### Azure AI Speech (Shiny.Speech.Azure)

```csharp
public static class AzureSpeechExtensions
{
    // Register Azure Speech with key and region
    IServiceCollection AddAzureSpeech(
        this IServiceCollection services,
        string subscriptionKey,
        string region,
        bool speechToText = true,
        bool textToSpeech = true
    );

    // Register Azure Speech with config object
    IServiceCollection AddAzureSpeech(
        this IServiceCollection services,
        AzureSpeechConfig config,
        bool speechToText = true,
        bool textToSpeech = true
    );
}
```

### AzureSpeechConfig

```csharp
public record AzureSpeechConfig
{
    required string SubscriptionKey { get; init; }
    required string Region { get; init; }
}
```

### ElevenLabs (Shiny.Speech.ElevenLabs)

```csharp
public static class ElevenLabsServiceCollectionExtensions
{
    // Combined: register STT (Scribe) + TTS — toggle either via flags
    IServiceCollection AddElevenLabsSpeech(
        this IServiceCollection services,
        string apiKey,
        bool speechToText = true,
        bool textToSpeech = true);
    IServiceCollection AddElevenLabsSpeech(
        this IServiceCollection services,
        ElevenLabsConfig config,
        bool speechToText = true,
        bool textToSpeech = true);

    // STT-only convenience
    IServiceCollection AddElevenLabsSpeechToText(this IServiceCollection services, string apiKey);
    IServiceCollection AddElevenLabsSpeechToText(this IServiceCollection services, ElevenLabsConfig config);

    // TTS-only convenience
    IServiceCollection AddElevenLabsTextToSpeech(this IServiceCollection services, string apiKey);
    IServiceCollection AddElevenLabsTextToSpeech(this IServiceCollection services, ElevenLabsConfig config);
}
```

### ElevenLabsConfig

```csharp
public record ElevenLabsConfig
{
    required string ApiKey { get; init; }
    string DefaultVoiceId { get; init; } = "21m00Tcm4TlvDq8ikWAM"; // Rachel
    string TextToSpeechModel { get; init; } = "eleven_multilingual_v2";
    string SpeechToTextModel { get; init; } = "scribe_v1";
}
```

> **ElevenLabs Scribe is request/response, not streaming.** `CloudSpeechToText` buffers the captured PCM until `Stop()` is called, wraps it in a WAV container, and posts a single multipart request to `/v1/speech-to-text`. One final `SpeechRecognitionResult` is yielded. For continuous partial results across long sessions, use Azure.

### Whisper on-device (Shiny.Speech.Whisper)

```csharp
using Shiny.Speech.Whisper;   // WhisperConfig, IWhisperTranscriber, WhisperModels, IWhisperModelStore, WhisperFactoryCache
using Whisper.net.Ggml;       // GgmlType, QuantizationType

public static class WhisperSpeechServiceCollectionExtensions   // namespace Shiny
{
    // Config + IWhisperModelStore + WhisperFactoryCache + IWhisperTranscriber. No IAudioSource needed.
    IServiceCollection AddWhisperTranscriber(this IServiceCollection services, WhisperConfig? config = null);

    // Everything above + ISpeechToTextService (live). Linux: AddLinuxAudio() first.
    IServiceCollection AddWhisperSpeechToText(this IServiceCollection services, WhisperConfig? config = null);
    IServiceCollection AddWhisperSpeechToText(this IServiceCollection services, GgmlType modelType,
        QuantizationType quantization = QuantizationType.NoQuantization);
}
```

### WhisperConfig

```csharp
public record WhisperConfig
{
    // Model (read on every load; change ModelType/Quantization to switch models at runtime)
    GgmlType ModelType { get; set; } = GgmlType.Base;
    QuantizationType Quantization { get; set; } = QuantizationType.NoQuantization;
    string? ModelPath { get; set; }                     // explicit .bin; else ModelDirectory + catalog file name
    string? ModelDirectory { get; set; }                // default WhisperModelStore.DefaultModelDirectory (per OS)
    bool AutoDownloadModel { get; set; } = true;        // false = throw FileNotFoundException when not downloaded
    Uri? ModelDownloadBaseUri { get; set; }             // mirror serving the same file names

    // Inference
    int? Threads { get; set; }                          // default min(ProcessorCount - 1, 4)
    bool UseGpu { get; set; } = true;                   // Metal on Apple silicon; CUDA/Vulkan need their runtime package
    string Language { get; set; } = "auto";             // live: overridden by SpeechRecognitionOptions.Culture
    bool Translate { get; set; }
    string? InitialPrompt { get; set; }
    bool CarryContextBetweenUtterances { get; set; }    // live only
    float NoSpeechThreshold { get; set; } = 0.6f;
    bool FilterNonSpeechAnnotations { get; set; } = true;

    // Live VAD
    int SilenceRmsThreshold { get; set; } = 500;
    int MinUtteranceDurationMs { get; set; } = 300;
    int MaxUtteranceDurationMs { get; set; } = 30_000;
    TimeSpan TranscriptionTimeout { get; set; } = TimeSpan.FromMinutes(5);
}
```

### File transcription

```csharp
public interface IWhisperTranscriber
{
    Task<WhisperTranscription> TranscribeFileAsync(string path, WhisperTranscriptionOptions? options = null, CancellationToken ct = default);
    Task<WhisperTranscription> TranscribeAsync(Stream wavStream, WhisperTranscriptionOptions? options = null, CancellationToken ct = default);
    Task<WhisperTranscription> TranscribeSamplesAsync(ReadOnlyMemory<float> samples16kMono, WhisperTranscriptionOptions? options = null, CancellationToken ct = default);
}

public record WhisperTranscriptionOptions
{
    string? Language { get; init; }                     // null = config
    bool? Translate { get; init; }
    string? InitialPrompt { get; init; }
    bool? FilterNonSpeechAnnotations { get; init; }
    IProgress<double>? Progress { get; init; }          // 0..1
    Action<WhisperSegment>? SegmentReceived { get; init; }
}

public sealed record WhisperTranscription(string Text, IReadOnlyList<WhisperSegment> Segments,
    string? Language, TimeSpan AudioDuration, TimeSpan ProcessingTime) { bool HasSpeech { get; } }
public sealed record WhisperSegment(TimeSpan Start, TimeSpan End, string Text, float Probability);

public static class WhisperAudio     // WAV (PCM 8/16/24/32, float 32/64, extensible) -> 16 kHz mono float
{
    const int SampleRate = 16000;
    static Task<float[]> ReadWavFileAsync(string path, CancellationToken ct = default);
    static Task<float[]> ReadWavAsync(Stream stream, CancellationToken ct = default);
    static float[] ReadWav(ReadOnlySpan<byte> wav);
    static float[] FromPcm16(ReadOnlySpan<byte> pcm, int sampleRate, int channels = 1);
    static float[] Resample(float[] input, int fromRate, int toRate);
}

public static class WhisperText { static string RemoveNonSpeechAnnotations(string text); }
```

### Models, download and loading

```csharp
public sealed record WhisperModelInfo(GgmlType Type, QuantizationType Quantization, string DisplayName,
    string FileName, Uri DownloadUri, long SizeBytes, string Sha256, bool IsEnglishOnly,
    int Speed, int Accuracy, string GoodFor)   // Speed/Accuracy 1..5
{
    bool IsQuantized { get; }
    string SizeDisplay { get; }   // "148 MB"
}

public enum WhisperDeviceClass { Desktop, Mobile, SingleBoardComputer }

public static class WhisperModels
{
    static IReadOnlyList<WhisperModelInfo> All { get; }
    static WhisperModelInfo? Find(GgmlType type, QuantizationType quantization = NoQuantization);
    static WhisperModelInfo? Find(WhisperConfig config);
    static WhisperModelInfo? FindByFileName(string fileName);
    static WhisperModelInfo GetRecommended(WhisperDeviceClass deviceClass, bool englishOnly = false);
    static WhisperModelInfo GetRecommended(bool englishOnly = false);   // for this device
    static WhisperDeviceClass CurrentDeviceClass { get; }
    static string GetFileName(GgmlType type, QuantizationType quantization = NoQuantization);
    static Uri GetDownloadUri(GgmlType type, QuantizationType quantization = NoQuantization, Uri? baseUri = null);
}

public enum WhisperModelFileState { Missing, WrongSize, NotAModel, Ready }
public readonly record struct WhisperDownloadProgress(long BytesDownloaded, long? TotalBytes) { double? Fraction { get; } }

public interface IWhisperModelStore
{
    string ModelDirectory { get; }
    string ConfiguredModelPath { get; }
    string GetModelPath(WhisperModelInfo model);                 // every member also has a (GgmlType, QuantizationType) overload
    WhisperModelFileState GetFileState(WhisperModelInfo model);
    bool IsDownloaded(WhisperModelInfo model);                   // exact size + ggml header
    IReadOnlyList<WhisperModelInfo> GetDownloadedModels();
    Task<string> DownloadAsync(WhisperModelInfo model, IProgress<WhisperDownloadProgress>? progress = null, CancellationToken ct = default);
    Task<bool> VerifyAsync(WhisperModelInfo model, CancellationToken ct = default);   // SHA-256
    bool Delete(WhisperModelInfo model);
    Task<string> ResolveAsync(IProgress<WhisperDownloadProgress>? progress = null, CancellationToken ct = default);
}
// WhisperModelStore(WhisperConfig config, ILogger<WhisperModelStore>? logger = null, HttpClient? httpClient = null)
// static string WhisperModelStore.DefaultModelDirectory

public sealed class WhisperFactoryCache : IDisposable    // one loaded model per file per process, shared
{
    Task PrepareAsync(IProgress<WhisperDownloadProgress>? downloadProgress = null, CancellationToken ct = default);
    bool IsLoaded { get; }
    string? RuntimeInfo { get; }                         // e.g. "MTL : EMBED_LIBRARY = 1 | CPU : NEON = 1 ..."
    static string? LoadedRuntime { get; }                // "Cpu", "Cuda", "CoreML"...
    void Unload();
}

public class WhisperSpeechToTextProvider : ISpeechToTextProvider, IDisposable
{
    Task PrepareAsync(CancellationToken ct = default);
}
```

> **Whisper is STT only and batch, not streaming.** There is no Whisper TTS. Live results all have
> `IsFinal = true`. `Shiny.Speech.Linux.Whisper` (`AddLinuxWhisperSpeechToText`, `Shiny.Speech.Linux.*`)
> has been removed; migrate to this package.

## Troubleshooting

### Speech recognition not working
- Call `RequestAccess()` first and check for `AccessState.Available`
- Ensure microphone permissions are declared in platform manifests
- Check `IsSupported` — some platforms/emulators don't support STT
- Make sure you're not calling `Start()` when already listening (it throws)

### No audio captured
- Ensure `AddAudioSource()` is registered (cloud providers auto-register this)
- Audio format is raw PCM (16kHz, 16-bit, mono) — not WAV or MP3
- Call `StopCaptureAsync()` when done to release the microphone

### Cloud provider not working
- Cloud providers automatically register `IAudioSource` and `IAudioPlayer` as needed
- Cloud providers replace the platform-native `ISpeechToTextService`/`ITextToSpeechService` registrations
- Verify API keys and region settings

### Browser/WASM speech not working
- `shiny-audio.js` ships in the `Shiny.Audio` package (`_content/Shiny.Audio/shiny-audio.js`) and loads automatically — do **not** add a `<script>` tag or copy it into `wwwroot`. If a stale `wwwroot/shiny-speech.js` exists from an older version (when consumers copied it manually), delete it
- Check browser support: `SpeechRecognition` is not supported in all browsers (Firefox lacks support as of 2026)
- `IAudioSource` **is** supported in the browser (raw PCM capture via the Web Audio API); `AudioProcessingOptions` maps to `getUserMedia` constraints (echo cancellation / noise suppression / auto gain)
- The browser will prompt for microphone permission automatically — no manifest entries needed

### TTS voice not found
- Use `GetVoicesAsync()` to list available voices for the target culture
- Voice availability varies by platform and cloud provider
- `VoiceInfo.Id` is platform-specific — don't hardcode across platforms

### ElevenLabs voices not loading
- API key must be valid and have available credits
- Voice listing requires network access
- Default voice ID (`21m00Tcm4TlvDq8ikWAM`) is the "Rachel" voice


### Parakeet on-device (Shiny.Speech.Parakeet)

```csharp
using Shiny.Speech.Parakeet;

public static class ParakeetSpeechServiceCollectionExtensions   // namespace Shiny
{
    // Config + IParakeetModelStore + ParakeetRecognizerCache + IParakeetTranscriber. No IAudioSource needed.
    IServiceCollection AddParakeetTranscriber(this IServiceCollection services, ParakeetConfig? config = null);
    // Everything above + ISpeechToTextService (live, split on pauses). Linux: AddLinuxAudio() first.
    IServiceCollection AddParakeetSpeechToText(this IServiceCollection services, ParakeetConfig? config = null);
    IServiceCollection AddParakeetSpeechToText(this IServiceCollection services, ParakeetModel model);
}

public enum ParakeetModel { TdtV3, TdtV2English, Ultra, Redux, Phonon2English }   // Ultra/Redux/Phonon2English: iOS + Mac Catalyst only
public enum ParakeetRuntime { SherpaOnnx, CoreML }

public record ParakeetConfig
{
    ParakeetModel Model { get; set; } = ParakeetModel.TdtV3;
    string? ModelPath { get; set; }                 // own folder: sherpa .int8.onnx files + tokens.txt, or (iOS) Model's RequiredEntries
    string? ModelDirectory { get; set; }            // default ParakeetModelStore.DefaultModelDirectory (per OS, .../shiny.speech/parakeet)
    bool AutoDownloadModel { get; set; } = true;
    int? Threads { get; set; }                      // sherpa-onnx only; default min(ProcessorCount - 1, 4)
    string Provider { get; set; } = "cpu";          // sherpa-onnx only
    TimeSpan? UnloadAfter { get; set; } = TimeSpan.FromMinutes(10);   // null = keep loaded
    int SilenceRmsThreshold { get; set; } = 500;    // live only
    int MinUtteranceDurationMs { get; set; } = 300;
    int MaxUtteranceDurationMs { get; set; } = 60_000;
    TimeSpan TranscriptionTimeout { get; set; } = TimeSpan.FromMinutes(5);
}

public sealed record ParakeetModelFile(string Name, long SizeBytes, string Sha256);   // Name may hold folders: "Encoder.mlmodelc/weights/weight.bin"
public sealed record ParakeetModelInfo(ParakeetModel Model, string DisplayName, string FolderName, Uri BaseUri,
    IReadOnlyList<ParakeetModelFile> Files, IReadOnlyList<string> Languages, string License)
{
    long SizeBytes { get; }
    bool IsEnglishOnly { get; }
    Uri GetDownloadUri(ParakeetModelFile file);
    bool Supports(string twoLetterLanguage);
    ParakeetRuntime Runtime { get; init; }
    int MinimumIosVersion { get; init; }            // 17, or 18 for Redux / Phonon-2; 0 for sherpa-onnx
    bool IsSupported { get; }                       // this platform's runtime and a new enough OS
    IReadOnlyList<string> RequiredEntries { get; }  // top-level files/folders the model's folder holds
}

public static class ParakeetModels
{
    ParakeetModelInfo TdtV3 { get; }               // 25 European languages: sherpa ~670 MB, or Core ML ~480 MB on iOS/Mac Catalyst
    ParakeetModelInfo TdtV2English { get; }        // English only: sherpa ~660 MB, or Core ML ~465 MB
    ParakeetModelInfo Ultra { get; }               // iOS/Mac Catalyst: more accurate than v3, 25 languages, ~630 MB
    ParakeetModelInfo Redux { get; }               // iOS/Mac Catalyst 18+: smallest, ~220 MB, slow first load
    ParakeetModelInfo Phonon2English { get; }      // iOS/Mac Catalyst 18+: English, fastest, ~380 MB
    IReadOnlyList<ParakeetModelInfo> All { get; }  // only what this device runs
    ParakeetModelInfo Get(ParakeetModel model);    // PlatformNotSupportedException for a Core ML-only model off Apple
    ParakeetModelInfo GetRecommended(bool englishOnly);
    ParakeetModelInfo? ForLanguage(string twoLetterLanguage);   // null: no Parakeet model, use Whisper
}

public enum ParakeetModelState { Missing, Partial, Ready }
public readonly record struct ParakeetDownloadProgress(long BytesDownloaded, long TotalBytes, string File) { double Fraction { get; } }

public interface IParakeetModelStore
{
    string ModelDirectory { get; }
    string GetModelDirectory(ParakeetModelInfo model);
    string ConfiguredModelDirectory { get; }
    ParakeetModelState GetState(ParakeetModelInfo model);
    bool IsDownloaded(ParakeetModelInfo model);
    IReadOnlyList<ParakeetModelInfo> GetDownloadedModels();
    Task<string> DownloadAsync(ParakeetModelInfo model, IProgress<ParakeetDownloadProgress>? progress = null, CancellationToken ct = default);
    Task<bool> VerifyAsync(ParakeetModelInfo model, CancellationToken ct = default);
    bool Delete(ParakeetModelInfo model);
    Task<string> ResolveAsync(IProgress<ParakeetDownloadProgress>? progress = null, CancellationToken ct = default);
}

public sealed class ParakeetRecognizerCache : IDisposable
{
    bool IsLoaded { get; }
    Task PrepareAsync(IProgress<ParakeetDownloadProgress>? downloadProgress = null, CancellationToken ct = default);
    void Unload();
}

public interface IParakeetTranscriber
{
    Task<ParakeetTranscription> TranscribeFileAsync(string path, CancellationToken ct = default);          // any PCM/float WAV
    Task<ParakeetTranscription> TranscribeAsync(Stream wavStream, CancellationToken ct = default);
    Task<ParakeetTranscription> TranscribeSamplesAsync(ReadOnlyMemory<float> samples, int sampleRate = 16000, CancellationToken ct = default);
    Task<ParakeetTranscription> TranscribePcm16Async(ReadOnlyMemory<byte> pcm, int sampleRate, int channels = 1, CancellationToken ct = default);
}

public sealed record ParakeetTranscription(string Text, TimeSpan AudioDuration, TimeSpan ProcessingTime) { bool HasSpeech { get; } }
```
