<script lang="ts">
  import { FiniteStateMachine } from "runed";
  type MyStates = "idle" | "recording";
  type MyEvents = "toggle";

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
</script>

<button {onclick}>
  {buttonText}
</button>
