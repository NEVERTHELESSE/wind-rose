<script>
  const infos = [
    { id: "1", title: "weight", value: "6.5kg" },
    { id: "2", title: "rims", value: "60 mm carbon" },
    { id: "3", title: "tyre", value: "28mm" },
    { id: "4", title: "pressure", value: "5.1bar" },
  ];
  const colors = ["dodgerblue", "yellow", "green"];
  let { active, updateColor } = $props();
</script>

<main class="absolute right-10 py-10 mt-30">
  <h4 class="text-5xl -rotate-270 my-20">SIMOOM</h4>
  <div class="flex">
    <div>
      <h6 class="text-5xl tracking-tighter font-bold">315</h6>
      <p class="text-right leading-0">NEW</p>
    </div>
    <div class="size-15 mx-2">
      <img src="/images/wall.png" alt="gear" class="gear" />
    </div>
  </div>
  <div class="my-10">
    {#each infos as info (info.id)}
      <div
        class="flex my-2 justify-between w-50 sm:w-70 rounded-2xl glow border border-gray-500 p-2 sm:py-3 sm:px-4"
      >
        <p class="capitalize">{info.title}</p>
        <b>{info.value}</b>
      </div>
    {/each}
  </div>

  <div class="flex items-center">
    <h5 class="text-2xl">Colors:</h5>
    {#each colors as color (color)}
      <button
        onclick={() => updateColor(color)}
        class={`size-10 cursor-pointer p-2 bg-yellow-500 mx-4 rounded-full ${active == color && "border-2 border-black"}`}
        style:background-color={color}
      >
        <span class="hidden">p</span>
      </button>
    {/each}
  </div>
</main>
