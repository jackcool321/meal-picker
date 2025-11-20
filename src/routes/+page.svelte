<script lang="ts">
  import { onMount } from "svelte";
  import "../styles/index.css";
  import rawData from "$lib/assets/data.json";
  import { ImageMap } from "$lib/assets/imageMap";

  interface Category {
    name: string;
    img: string;
    items: string[];
  }

  interface Dish {
    name: string;
    categoryName: string;
    img: string;
    uniqueKey: number;
  }

  let buttonEl: HTMLButtonElement | null = null;
  let rolling = false;
  let allDishes: Dish[] = [];
  let visibleCards: Dish[] = [];
  let idCounter = 0;

  let transitionDuration = 300; 

  onMount(() => {
    if (buttonEl) {
      buttonEl.classList.add("animate", "active");
      setTimeout(() => buttonEl?.classList.remove("animate"), 1000);
      setTimeout(() => buttonEl?.classList.remove("active"), 2000);
    }

    (rawData.menu as Category[]).forEach((category) => {
    const imgUrl = ImageMap[category.img] || ImageMap[`${category.name}.jpg`];

    category.items.forEach((itemName) => {
      allDishes.push({
        name: itemName,
        categoryName: category.name,
        img: imgUrl,
        uniqueKey: 0
      });
    });
  });

    visibleCards = [getNewDish(), getNewDish(), getNewDish()];
  });

  function getNewDish(): Dish {
    const randomDish = allDishes[Math.floor(Math.random() * allDishes.length)];
    return { ...randomDish, uniqueKey: idCounter++ };
  }

  function shiftCards() {
    const newCard = getNewDish();
    visibleCards = [...visibleCards.slice(1), newCard];
  }

  function startRoll() {
    if (rolling || allDishes.length === 0) return;
    rolling = true;
    
    let speed = 300;
    let minSpeed = 80;
    let steps = 0;
    let timer: any;
    
    const runLoop = () => {
      steps++;

      if (steps < 5) {
        speed -= 40;
        transitionDuration = 300; 
      } else if (steps >= 5 && steps < 30) {
        speed = minSpeed;
        transitionDuration = minSpeed - 10; 
      } else {
        speed += 60;
        transitionDuration = 400; 
        if (steps > 38) speed += 150;
      }

      shiftCards();

      if (speed >= 600) {
        clearTimeout(timer);
        rolling = false;
      } else {
        timer = setTimeout(runLoop, speed);
      }
    };

    runLoop();
  }

  function toggleFAQ() {
    if (!buttonEl) return;
    buttonEl.classList.add("active", "animate");
    setTimeout(() => buttonEl?.classList.remove("animate"), 1000);
    setTimeout(() => buttonEl?.classList.remove("active"), 2000);
  }

  function getPosClass(index: number) {
    if (index === 0) return 'pos-left';
    if (index === 1) return 'pos-center';
    return 'pos-right';
  }
</script>

<div class="container">
  <button bind:this={buttonEl} class="faq-button" on:click={toggleFAQ}>
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 512">
      <path
        d="M80 160c0-35.3 28.7-64 64-64h32c35.3 0 64 28.7 64 64v3.6c0 21.8-11.1 42.1-29.4 53.8l-42.2 27.1c-25.2 16.2-40.4 44.1-40.4 74V320c0 17.7 14.3 32 32 32s32-14.3 32-32v-1.4c0-8.2 4.2-15.8 11-20.2l42.2-27.1c36.6-23.6 58.8-64.1 58.8-107.7V160c0-70.7-57.3-128-128-128H144C73.3 32 16 89.3 16 160c0 17.7 14.3 32 32 32s32-14.3 32-32zm80 320a40 40 0 1 0 0-80 40 40 0 1 0 0 80z"
      />
    </svg>
    <span class="tooltip">Today's food?</span>
  </button>

  <div class="card-stage">
    {#each visibleCards as card, i (card.uniqueKey)}
      <div 
        class="card {getPosClass(i)}"
        style="transition-duration: {transitionDuration}ms;"
        >
        <div class="card-photo">
          <img src="{card.img}" alt="">
        </div>
        <div class="card-content {i === 1 ? 'main' : 'side'}">
          <span class="dish-cat">{card.categoryName}</span>
          <h2 class="dish-title">{card.name}</h2>
        </div>

        <div class="overlay" style="opacity: {i === 1 ? 0 : 0.7}"></div>
      </div>
    {/each}
  </div>

  <div 
    class="picker-btn" 
    class:disabled={rolling}
    on:click={() => !rolling && startRoll()}
    role="button"
    tabindex="0"
    on:keydown={(e) => (e.key === 'Enter' || e.key === ' ') && !rolling && startRoll()}
  >
    {rolling ? 'Shuffling...' : 'Picker Now'}
  </div>
</div>