<script lang="ts">
  import { options } from "../bikeOption";
  let scroll = $state(10);
  function scrollRight() {
    scroll += 10;
  }
  function scrollLeft() {
    scroll -= 10;
  }
</script>

<main class="bg-[pink] w-full h-screen py-7 px-2 sm:p-12">
  <div class="flex justify-around w-full items-center">
    <h5 class="text-2xl sm:text-8xl text-[#940000] my-3 sm:my-20">
      SIX WINDS. PICK ONE.
    </h5>
    <div class="w-25 sm:w-100 flex justify-around">
      <button
        class="w-10 sm:size-20 border rounded-full flex-center text-2xl sm:text-5xl"
        onclick={scrollRight}
      >
        &larr;
      </button>
      <button
        onclick={scrollLeft}
        class="w-10 sm:size-20 border rounded-full flex-center text-2xl sm:text-5xl"
      >
        &rarr;
      </button>
    </div>
  </div>
  <div class="flex my-5 overflow-hidden">
    <div class={`flex  duration-700 scroll-smooth`}>
      {#each options as option}
        <div
          class="min-w-80 sm:min-w-90 flow mr-2 sm:mx-6 h-120 cursor-pointer relative box-first rounded-2xl bg-white overflow-hidden flex flex-col justify-around"
        >
          <img src={option.src} alt="bicycle" />
          <div class="px-4">
            <h5 class="text-5xl uppercase">{option.title}</h5>
            <div class="flex justify-between">
              <p>Trime Trial</p>
              <h3 class="text-2xl font-bold">
                ₦{option.amount.toLocaleString()}
              </h3>
            </div>
          </div>
        </div>
      {/each}
    </div>
  </div>
</main>
