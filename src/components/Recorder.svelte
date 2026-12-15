<script lang="ts">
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

  const isRecording = $derived(recordingState.current === "recording");
  const isIdle = $derived(recordingState.current === "idle");

  const startRecording = async () => {
    mediaStream = await navigator.mediaDevices.getUserMedia({ audio: true });
    mediaRecorder = new MediaRecorder(mediaStream);
    recordingState.send("toggle");
  };

  const stopRecording = () => {};
</script>

{#snippet idle()}
  <button onclick={startRecording}>Record</button>
{/snippet}

{#snippet recording()}
  <button onclick={stopRecording}>Stop</button>
{/snippet}

{#if isRecording}
  {@render recording()}
{/if}

{#if isIdle}
  {@render idle()}
{/if}
