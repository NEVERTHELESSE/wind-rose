<script lang="ts">
  export const ssr = false;
  import BikeInfo from "./bikeInfo.svelte";
  import { onMount } from "svelte";
  let active = $state("dodgerblue");
  function updateColor(color: string) {
    active = color;
  }
  const options = ["dodgerblue", "yellow", "green"];
  let container: any;

  onMount(async () => {
    const { default: gsap } = await import("gsap");
    const { ScrollTrigger } = await import("gsap/ScrollTrigger");

    const mm = gsap.matchMedia();
    gsap.registerPlugin(ScrollTrigger);
    const ctx = gsap.context(() => {
      mm.add("(min-width: 767px)", () => {
        gsap.to(".bike", {
          x: 300,
          y: 900,
          rotateY: -180,
          scrollTrigger: {
            trigger: container,
            start: "top top",
            end: "bottom top",
            scrub: 1,
          },
        });
      });
      mm.add("(max-width: 767px)", () => {
        gsap.to(".bike", {
          // x: 300,
          y: 850,
          rotateY: -180,
          scrollTrigger: {
            trigger: container,
            start: "top top",
            end: "bottom top",
            scrub: 1,
          },
        });
      });
    }, container);
    return () => ctx.revert();
  });
</script>

<div
  class="w-screen relative h-screen bg-blue-500 p-2 sm:p-6 text-white box-second"
  style:background-color={active}
>
  <header class="flex justify-between items-center">
    <div
      class="bg-gray-400 p-1 sm:p-3 w-max rounded-full text-white sm:font-bold shadows"
    >
      LANDING PAGE
    </div>
    <div class="flex sm:w-100 justify-around">
      <a href="#bikes"> Bikes </a>
      <a href="#bikes" class="mx-2"> Spec </a>
      <a href="#bikes"> Find your size </a>
    </div>
    <div
      class="bg-white text-black px-2 py-1 sm:py-3 sm:px-6 w-max rounded-full font-bold shadows"
    >
      Garage
    </div>
  </header>

  <div
    class="absolute h-[90%] items-center flex justify-between flex-col py-40"
  >
    <h4 class="text-5xl rotate-270">ZEPHER</h4>
    <div>
      <div class="flex items-end">
        <h3 class="text-9xl leading-20 mr-3">8</h3>
        <div>
          <h5>Gale</h5>
          <p>62 - 74 km/h</p>
        </div>
      </div>
      <h5 class="text-3xl font-[baser]">Aero road racer</h5>
      <p>Cold, dry and always in a hurry!</p>
    </div>
    <button class="shadow bg-white text-black px-4 py-3 rounded-full my-6 w-50">
      1 Piece Price <span>€7,900</span>
    </button>
  </div>

  <div class="absolute top-0 sm:top-auto w-full h-full flex-center">
    <h1
      class="text-[10rem] sm:text-[20rem] rotate-90 lg:rotate-0 lg:text-[25rem] sm:tracking-tighter"
    >
      SANTA-CRUZ
    </h1>
    <div class="absolute w-100 sm:w-150 lg:w-250 z-200">
      {#key options.find((r) => r === active)}
        <img
          src={`/images/santa${active}.png`}
          alt="Product"
          class="animate-image"
        />
      {/key}
    </div>
    <div bind:this={container} class="absolute w-100 sm:w-150 lg:w-250 z-200">
      {#key options.find((r) => r === active)}
        <img
          bind:this={container}
          src={`/images/santa${active}.png`}
          alt="Product"
          class="bike"
        />
      {/key}
    </div>
  </div>
  <BikeInfo {active} {updateColor} />
</div>
