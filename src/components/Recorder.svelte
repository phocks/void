<script lang="ts">
  import { FiniteStateMachine } from "runed";
  import { onMount } from "svelte";

  type MyStates = "idle" | "recording";
  type MyEvents = "toggle";

  let mediaRecorder: MediaRecorder | null = null;
  let mediaStream: MediaStream | null = null;
  let audioChunks: BlobPart[] = [];

  mediaStream = await navigator.mediaDevices.getUserMedia({ audio: true });
  mediaRecorder = new MediaRecorder(mediaStream);

  const recordingState = new FiniteStateMachine<MyStates, MyEvents>("idle", {
    idle: {
      toggle: "recording",
    },
    recording: {
      toggle: "idle",
    },
  });

  const onclick = () => {
    recordingState.send("toggle");
  };

  const buttonText = $derived(
    recordingState.current === "idle" ? "Record" : "Stop",
  );

  onMount(() => {
    const init = async () => {
      // mediaStream = await navigator.mediaDevices.getUserMedia({ audio: true });
      // mediaRecorder = new MediaRecorder(mediaStream);
    };

    init();
  });
</script>

<button {onclick}>
  {buttonText}
</button>
