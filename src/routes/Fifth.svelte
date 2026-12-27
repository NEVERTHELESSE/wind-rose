<script lang="ts">
  let video: any;
  let moving = $state(false);

  function startVideo() {
    console.log("start");
  }
  function stopVideo() {
    console.log("stop");
  }
</script>

<main>
  <video
    onscroll={startVideo}
    onscrollend={stopVideo}
    bind:this={video}
    src="/video/house2.mp4"
    preload="auto"
    muted
    playsinline
  ></video>
</main>
