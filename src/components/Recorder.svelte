<script lang="ts">
  import { List } from "immutable";
  import { onDestroy } from "svelte";
  import { FiniteStateMachine } from "runed";
  import { match, P } from "ts-pattern";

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

  const startRecording = async () => {
    mediaStream = await navigator.mediaDevices.getUserMedia({
      audio: true,
    });

    mediaRecorder = new MediaRecorder(mediaStream);
    mediaRecorder.start();

    mediaRecorder.ondataavailable = (event) => {
      audioChunks = audioChunks.push(event.data);
    };

    mediaRecorder.onstop = (e) => {
      const blob = new Blob(audioChunks.toArray(), {
        type: "audio/webm; codecs=opus",
      });
      audioChunks = audioChunks.clear();

      const audioURL = URL.createObjectURL(blob);

      const link = document.createElement("a");
      link.href = audioURL;
      link.download = `recording.webm`;

      link.click();

      URL.revokeObjectURL(audioURL);
      stopMediaStream();
    };

    recordingState.send("toggle");
  };

  const stopRecording = () => {
    mediaRecorder?.stop();
    recordingState.send("toggle");
  };

  const stopMediaStream = () => {
    mediaStream?.getTracks().forEach((track) => track.stop());
    mediaStream = null;
  };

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

  const currentView = $derived(
    match(recordingState.current)
      .with("idle", () => idle)
      .with("recording", () => recording)
      .exhaustive(),
  );
</script>

{#snippet idle()}
  <button onclick={startRecording}>Record</button>
{/snippet}

{#snippet recording()}
  <button onclick={stopRecording}>Stop</button>
{/snippet}

{@render currentView()}
