<main class="w-full flex items-center justify-center h-screen">
  <div class="parent">
    <div class="box">
      <p>css snippet</p>
    </div>
  </div>
</main>

<style>
  .parent {
    width: 400px;
    height: 400px;
    background-color: aqua;
    position: relative;
    transition: transform 0.6s linear;
  }

  .box {
    width: inherit;
    height: inherit;
    background-color: dodgerblue;
    transform-origin: top left;
    transform: perspective(800px) rotateX(60deg);
  }
</style>
