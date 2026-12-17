<script lang="ts">
  import { Result } from "@praha/byethrow";
  import { List } from "immutable";
  import {
    Input,
    Output,
    Conversion,
    BlobSource,
    BufferTarget,
    WebMOutputFormat,
    WEBM,
    OGG,
    MP4,
  } from "mediabunny";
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

  const stopMediaStream = () => {
    mediaStream?.getTracks().forEach((track) => track.stop());
    mediaStream = null;
  };

  const convertToWebM = (recordedBlob: Blob) => {
    let input: Input | undefined;

    return Result.pipe(
      Result.try({
        try: async () => {
          input = new Input({
            source: new BlobSource(recordedBlob),
            formats: [WEBM, OGG, MP4],
          });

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
              sampleRate: 48000,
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
        },
        catch: (error) =>
          new Error("Audio conversion failed", { cause: error }),
      }),

      Result.inspect(() => input?.dispose()),
      Result.inspectError(() => input?.dispose()),
    );
  };

  const downloadBlob = (blob: Blob) =>
    Result.try({
      try: () => {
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

  const startRecording = () =>
    Result.pipe(
      Result.try({
        try: async () => {
          const mimeType = "audio/webm;codecs=opus";
          const bitrate = 24000;

          if (!MediaRecorder.isTypeSupported(mimeType)) {
            throw new Error("MIME type recording is not supported");
          }

          mediaStream = await navigator.mediaDevices.getUserMedia({
            audio: {
              channelCount: 1,
            },
          });

          const recorder = new MediaRecorder(mediaStream, {
            mimeType,
            audioBitsPerSecond: bitrate,
          });

          mediaRecorder = recorder;

          // Register handlers before starting.
          recorder.ondataavailable = (event) => {
            audioChunks = audioChunks.push(event.data);
          };

          recorder.onstop = async () => {
            const recordedBlob = new Blob(audioChunks.toArray(), {
              type: recorder.mimeType,
            });

            audioChunks = audioChunks.clear();

            stopMediaStream();

            await Result.pipe(
              convertToWebM(recordedBlob),
              Result.andThen(downloadBlob),
              Result.inspectError((error) =>
                console.error("Audio processing failed:", error),
              ),
            );
          };

          recorder.start();
          recordingState.send("toggle");
        },
        catch: (error) =>
          new Error("Could not start recording", { cause: error }),
      }),

      Result.inspectError((error) => {
        console.error("Recording failed:", error);

        if (mediaRecorder) {
          mediaRecorder.onstop = null;
          mediaRecorder.ondataavailable = null;

          if (mediaRecorder.state !== "inactive") {
            mediaRecorder.stop();
          }

          mediaRecorder = null;
        }

        stopMediaStream();
        audioChunks = audioChunks.clear();
      }),
    );

  const stopRecording = () =>
    Result.pipe(
      Result.try({
        try: () => {
          if (!mediaRecorder || mediaRecorder.state === "inactive") {
            throw new Error("No active recording");
          }

          mediaRecorder.stop();
          recordingState.send("toggle");
        },
        catch: (error) =>
          new Error("Could not stop recording", { cause: error }),
      }),
      Result.inspectError((error) => {
        console.error("Stopping recording failed:", error);
      }),
    );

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

  onDestroy(() => {
    if (mediaRecorder) {
      mediaRecorder.onstop = null;
      mediaRecorder.ondataavailable = null;

      if (mediaRecorder.state !== "inactive") {
        mediaRecorder.stop();
      }
    }

    stopMediaStream();
    audioChunks = audioChunks.clear();
  });
</script>

{#snippet idle()}
  <button onclick={startRecording}>Record</button>
{/snippet}

{#snippet recording()}
  <button onclick={stopRecording}>Stop</button>
{/snippet}

<div data-recorder-root>
  {@render currentView()}
</div>
