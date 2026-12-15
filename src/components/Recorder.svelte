<script lang="ts">
  import { onDestroy } from "svelte";
  import { FiniteStateMachine } from "runed";
  import { match, P } from "ts-pattern";

  type MyStates = "idle" | "recording";
  type MyEvents = "toggle";

  let mediaRecorder: MediaRecorder | null = null;
  let mediaStream: MediaStream | null = null;
  let audioChunks: BlobPart[] = [];

  const recordingState = new FiniteStateMachine<MyStates, MyEvents>("idle", {
    idle: {
      toggle: "recording",
    },
    recording: {
      toggle: "idle",
    },
  });

  const currentView = $derived(
    match(recordingState.current)
      .with("idle", () => idle)
      .with("recording", () => recording)
      .exhaustive(),
  );

  const startRecording = async () => {
    mediaStream = await navigator.mediaDevices.getUserMedia({
      audio: {
        echoCancellation: false,
        noiseSuppression: false,
        autoGainControl: false,
        channelCount: 1,
        sampleRate: 48000,
      },
    });

    mediaRecorder = new MediaRecorder(mediaStream);
    mediaRecorder.start();

    mediaRecorder.ondataavailable = (e) => {
      audioChunks.push(e.data);
    };

    mediaRecorder.onstop = (e) => {
      const blob = new Blob(audioChunks, { type: "audio/webm; codecs=opus" });
      audioChunks = [];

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
    // Detach handlers so destroying the component doesn't trigger a download
    if (mediaRecorder) {
      mediaRecorder.onstop = null;
      mediaRecorder.ondataavailable = null;

      if (mediaRecorder.state !== "inactive") {
        mediaRecorder.stop();
      }
    }

    stopMediaStream();
    audioChunks = [];
  });
</script>

{#snippet idle()}
  <button onclick={startRecording}>Record</button>
{/snippet}

{#snippet recording()}
  <button onclick={stopRecording}>Stop</button>
{/snippet}

{@render currentView()}
