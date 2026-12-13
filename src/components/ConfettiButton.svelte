<script lang="ts">
  const party = async () => {
    const { default: confetti } = await import("canvas-confetti");
    confetti();
  };
</script>

<button onclick={party}>Party!!</button>
