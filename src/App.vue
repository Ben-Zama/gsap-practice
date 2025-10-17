<template>
  <div class="p-5">
    <!-- Gsap text -->
    <div class="mt-10">
      <h2
        class="heading mt-5 text-4xl font-bold text-green-500 opacity-0 translate-y-10"
      >
        GSAP
      </h2>
      <div class="mt-5 pr-20">
        <p class="paragraph">
          GSAP (GreenSock Animation Platform) is a fast and flexible JavaScript
          library for creating smooth, professional-grade animations. It’s
          widely used by developers and designers to animate HTML, CSS, and
          JavaScript properties with precise control and performance that
          outshines most CSS-only approaches.
        </p>
        <br />
        <p class="paragraph">
          With GSAP, you can easily build timelines, chain animations, and
          control motion with natural easing effects. It’s ideal for animating
          elements like text, buttons, and images—or even complex scenes
          involving multiple moving parts—all while keeping code clean and
          efficient.
        </p>
        <br />
        <p class="paragraph">
          Beyond basic transitions, GSAP supports plugins like ScrollTrigger,
          which lets you animate elements based on scroll position, and
          SplitText for detailed text effects. Together, these tools make it
          easy to add dynamic, eye-catching motion that brings websites and
          interfaces to life.
        </p>
      </div>
    </div>
    <hr class="mt-5" />

    <!-- Gsap to -->
    <div class="mt-10">
      <p class="text-2xl">Gsap To</p>
      <div class="blue-box mt-5 w-20 h-20 bg-blue-500 rounded-lg"></div>
    </div>
    <hr class="mt-5" />

    <!-- Gsap from -->
    <div class="mt-10">
      <p class="text-2xl">Gsap From</p>
      <div class="red-box mt-5 w-20 h-20 bg-red-500 rounded-lg"></div>
    </div>
    <hr class="mt-5" />

    <!-- Gsap from-to -->
    <div class="mt-10">
      <p class="text-2xl">Gsap From-to</p>
      <div class="green-box mt-5 w-20 h-20 bg-green-500 rounded-lg"></div>
    </div>
    <hr class="mt-5" />

    <!-- Gsap timeline -->
    <div class="mt-10">
      <p class="text-2xl">Gsap Timeline</p>
      <div class="yellow-box mt-5 w-20 h-20 bg-yellow-500 rounded-lg"></div>
      <button
        @click="tl.paused() ? tl.play() : tl.pause()"
        class="mt-5 bg-yellow-500 py-1 px-4 text-black cursor-pointer rounded-lg transition-all hover:bg-yellow-600 hover:scale-105"
      >
        Pause/Play
      </button>
    </div>

    <!-- Gsap Scrolltrigger -->
    <div class="mt-32">
      <p class="text-2xl">Gsap ScrollTrigger</p>
      <div ref="scrollRef" class="mt-10">
        <div class="target w-20 h-20 bg-pink-500 rounded-lg"></div>
        <div class="target w-20 h-20 bg-orange-500 rounded-lg"></div>
      </div>
    </div>

    <!-- Gsap stagger -->
    <div class="mt-10 mb-25">
      <p class="text-2xl">Gsap Stagger</p>
      <div class="flex gap-10">
        <div class="stagger-box mt-5 w-10 h-20 bg-indigo-100 rounded-lg"></div>
        <div class="stagger-box mt-5 w-10 h-20 bg-indigo-200 rounded-lg"></div>
        <div class="stagger-box mt-5 w-10 h-20 bg-indigo-300 rounded-lg"></div>
        <div class="stagger-box mt-5 w-10 h-20 bg-indigo-400 rounded-lg"></div>
        <div class="stagger-box mt-5 w-10 h-20 bg-indigo-500 rounded-lg"></div>
        <div class="stagger-box mt-5 w-10 h-20 bg-indigo-600 rounded-lg"></div>
        <div class="stagger-box mt-5 w-10 h-20 bg-indigo-700 rounded-lg"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/all";

gsap.registerPlugin(ScrollTrigger);

const scrollRef = ref(null);

onMounted(() => {
  //text
  gsap.to(".heading", {
    ease: "power1.inOut",
    duration: 1,
    opacity: 1,
    y: 0,
  });
  gsap.fromTo(
    ".paragraph",
    {
      y: 10,
      opacity: 0,
    },
    {
      y: 0,
      opacity: 1,
      delay: 1,
      stagger: 0.5,
    }
  );
  // to
  gsap.to(".blue-box", {
    rotation: 360,
    x: 200,
    duration: 1.5,
    repeat: -1,
    ease: "power1.inOut",
  });

  // from
  gsap.from(".red-box", {
    rotation: 360,
    x: 500,
    duration: 1.5,
    repeat: -1,
    ease: "power1.inOut",
  });

  // from to
  gsap.fromTo(
    ".green-box",
    {
      x: 0,
      borderRadius: 0,
    },
    {
      x: 200,
      borderRadius: "100%",
      duration: 2,
      repeat: -1,
      yoyo: true,
      ease: "bounce.Out",
    }
  );

  // timeline
  const tl = gsap.timeline({ delay: 2, repeat: -1, yoyo: true });
  tl.to(".yellow-box", {
    x: 100,
    duration: 2,
  })
    .to(".yellow-box", {
      x: 200,
      borderRadius: "50%",
      duration: 1,
      ease: "expo.out",
    })
    .to(".yellow-box", {
      y: -50,
      scale: 1.5,
      duration: 2,
      ease: "elastic.inOut",
    });

  // stagger
  gsap.to(".stagger-box", {
    y: 100,
    duration: 1,
    yoyo: true,
    repeat: -1,
    ease: "sine.out",
    stagger: {
      amount: 1,
      from: "random",
    },
  });

  // scroll trigger
  const boxes = gsap.utils.toArray(scrollRef.value.querySelectorAll(".target"));
  boxes.forEach((box) => {
    gsap.to(box, {
      x: 150 * (boxes.indexOf(box) + 5),
      rotation: 360,
      borderRadius: "50%",
      scale: 1.5,
      scrollTrigger: {
        trigger: box,
        start: "bottom bottom",
        end: "top 20%",
        scrub: 2.5,
      },
    });
  });
});

/* const pausePlay = ()=> {
  if (tl.paused()) {
    tl.play()
  }
  else {
    tl.pause()
  }
} */
</script>