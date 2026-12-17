<script lang="ts">
  import { Result } from "@praha/byethrow";
  import { List, OrderedMap } from "immutable";

  import { onMount, onDestroy } from "svelte";
  import { FiniteStateMachine } from "runed";
  import { match } from "ts-pattern";

  type RecorderStates = "idle" | "recording";
  type RecorderEvents = "toggle";

  let mediaRecorder: MediaRecorder | null = null;
  let mediaStream: MediaStream | null = null;
  let audioChunks = List<BlobPart>();

  const recordingState = new FiniteStateMachine<RecorderStates, RecorderEvents>(
    "idle",
    {
      idle: {
        toggle: "recording",
      },
      recording: {
        toggle: "idle",
      },
    },
  );

  type SideEffect = () => void;

  const stopMediaStream = (stream: MediaStream | null): SideEffect => {
    return () => {
      stream?.getTracks().forEach((track) => track.stop());
    };
  };

  const cleanupEffects = OrderedMap<string, SideEffect>().set(
    "stopMicrophone",
    stopMediaStream(mediaStream),
  );

  // Convert the recording to WebM / Opus.
  const convertToWebM = Result.fn({
    try: async (recordedBlob: Blob) => {
      const {
        Input,
        BlobSource,
        WEBM,
        OGG,
        MP4,
        Output,
        WebMOutputFormat,
        BufferTarget,
        Conversion,
        Quality,
      } = await import("mediabunny");

      const input = new Input({
        source: new BlobSource(recordedBlob),
        formats: [WEBM, OGG, MP4],
      });

      try {
        const target = new BufferTarget();

        const output = new Output({
          format: new WebMOutputFormat(),
          target,
        });

        const conversion = await Conversion.init({
          input,
          output,
          audio: {
            codec: "opus",
            numberOfChannels: 1,
            sampleRate: 16_000,
            quality: new Quality({ bitrate: 16_000 }),
          },
        });

        if (!conversion.isValid) {
          throw new Error(
            conversion.discardedTracks.map(({ reason }) => reason).join(", "),
          );
        }

        await conversion.execute();

        return new Blob([target.buffer!], {
          type: await output.getMimeType(),
        });
      } finally {
        input.dispose();
      }
    },
    catch: (error) => new Error("Audio conversion failed", { cause: error }),
  });

  // Download the resulting Blob.
  const downloadBlob = Result.fn({
    try: (blob: Blob) => {
      const audioURL = URL.createObjectURL(blob);

      const link = document.createElement("a");
      link.href = audioURL;
      link.download = "recording.webm";

      link.click();

      URL.revokeObjectURL(audioURL);

      console.log("Downloaded:", blob.type, blob.size);
    },
    catch: (error) => new Error("Audio download failed", { cause: error }),
  });

  // Start recording.
  const startRecording = Result.fn({
    try: async () => {
      const bitrate = 24_000;

      mediaStream = await navigator.mediaDevices.getUserMedia({
        audio: {
          channelCount: 1,
        },
      });

      const recorder = new MediaRecorder(mediaStream, {
        audioBitsPerSecond: bitrate,
      });

      mediaRecorder = recorder;
      audioChunks = audioChunks.clear();

      // Collect audio chunks.
      recorder.ondataavailable = (event) => {
        if (event.data.size > 0) {
          audioChunks = audioChunks.push(event.data);
        }
      };

      // Process recording when stopped.
      recorder.onstop = () => {
        const recordedBlob = new Blob(audioChunks.toArray(), {
          type: recorder.mimeType,
        });

        audioChunks = audioChunks.clear();
        const stop = cleanupEffects.get("stopMicrophone");
        stop?.();
        mediaStream = null;
        mediaRecorder = null;

        void processRecording(recordedBlob);
      };

      recorder.start();
      recordingState.send("toggle");
    },
    catch: (error) => new Error("Could not start recording", { cause: error }),
  });

  // Stop recording.
  const stopRecording = Result.fn({
    try: () => {
      if (!mediaRecorder || mediaRecorder.state === "inactive") {
        throw new Error("No active recording");
      }

      mediaRecorder.stop();
      recordingState.send("toggle");
    },
    catch: (error) => new Error("Could not stop recording", { cause: error }),
  });

  // Convert and download.
  const processRecording = async (recordedBlob: Blob) => {
    const conversion = await convertToWebM(recordedBlob);

    match(conversion)
      .with({ type: "Success" }, ({ value }) => {
        const download = downloadBlob(value);

        match(download)
          .with({ type: "Success" }, () => {
            console.log("Audio processing completed.");
          })
          .with({ type: "Failure" }, ({ error }) => {
            console.error("Download failed:", error);
          })
          .exhaustive();
      })
      .with({ type: "Failure" }, ({ error }) => {
        console.error("Conversion failed:", error);
      })
      .exhaustive();
  };

  // Handle starting.
  const handleStartRecording = async () => {
    const result = await startRecording();

    match(result)
      .with({ type: "Success" }, () => {})
      .with({ type: "Failure" }, ({ error }) => {
        console.error("Recording failed:", error);

        if (mediaRecorder) {
          mediaRecorder.onstop = null;
          mediaRecorder.ondataavailable = null;

          if (mediaRecorder.state !== "inactive") {
            mediaRecorder.stop();
          }

          mediaRecorder = null;
        }

        const stop = cleanupEffects.get("stopMicrophone");
        stop?.();
        mediaStream = null;
        audioChunks = audioChunks.clear();
      })
      .exhaustive();
  };

  // Handle stopping.
  const handleStopRecording = () => {
    const result = stopRecording();

    match(result)
      .with({ type: "Success" }, () => {})
      .with({ type: "Failure" }, ({ error }) => {
        console.error("Stopping recording failed:", error);
      })
      .exhaustive();
  };

  // Select the appropriate UI.
  const currentView = $derived(
    match(recordingState.current)
      .with("idle", () => idle)
      .with("recording", () => recording)
      .exhaustive(),
  );

  onMount(() => {
    const id = crypto.randomUUID();

    console.log("Recorder mounted:", id);

    return () => {
      console.log("Recorder unmounted:", id);
    };
  });

  // Release resources when destroyed.
  onDestroy(() => {
    if (mediaRecorder) {
      mediaRecorder.onstop = null;
      mediaRecorder.ondataavailable = null;

      if (mediaRecorder.state !== "inactive") {
        mediaRecorder.stop();
      }

      mediaRecorder = null;
    }

    const stop = cleanupEffects.get("stopMicrophone");
    stop?.();
    mediaStream = null;
    audioChunks = audioChunks.clear();
  });
</script>

{#snippet idle()}
  <button onclick={handleStartRecording}>Record</button>
{/snippet}

{#snippet recording()}
  <button onclick={handleStopRecording}>Stop</button>
{/snippet}

<div data-recorder-root>
  {@render currentView()}
</div>
