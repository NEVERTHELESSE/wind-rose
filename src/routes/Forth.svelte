<script lang="ts">
  import { onMount } from "svelte";
  // import gsap from "gsap";
  // import { ScrollTrigger } from "gsap/ScrollTrigger";

  let video: any;
  let section: any;

  onMount(async () => {
    const { default: gsap } = await import("gsap");
    const { ScrollTrigger } = await import("gsap/ScrollTrigger");
    gsap.registerPlugin(ScrollTrigger);
    let tween: any;

    const setupAnimation = () => {
      if (!video.duration || !Number.isFinite(video.duration)) return;

      tween = gsap.to(video, {
        currentTime: video.duration,
        ease: "none",
        scrollTrigger: {
          trigger: section,
          start: "top top",
          end: "+=3000",
          scrub: true,
          pin: true,
        },
      });

      ScrollTrigger.refresh();
    };

    video.addEventListener("loadedmetadata", setupAnimation);

    // Handle videos whose metadata has already loaded
    if (video.readyState >= 1) {
      setupAnimation();
    }

    return () => {
      video.removeEventListener("loadedmetadata", setupAnimation);
      tween?.scrollTrigger?.kill();
      tween?.kill();
    };
  });
</script>

<section bind:this={section} class="video-section">
  <video
    bind:this={video}
    // src="/video/house.webm"
    src="/video/house2.mp4"
    muted
    playsinline
    preload="auto"
  ></video>
</section>

<style>
  .video-section {
    width: 100%;
    height: 100vh;
    overflow: hidden;
  }

  video {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }
</style>
