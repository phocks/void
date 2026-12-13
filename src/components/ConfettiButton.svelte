<script lang="ts">
  import confetti from "canvas-confetti";

  var scalar = 4;
  var pineapple = confetti.shapeFromText({ text: '🍍', scalar });

  const party = () => {
    confetti({
      particleCount: 100,
      startVelocity: 30,
      spread: 360,
      origin: {
        x: Math.random(),
        // since they fall down, start a bit higher than random
        y: Math.random() - 0.2
      }
    });
  };
</script>

<button onclick={party}>Party!!</button>
