<script lang="ts">
  import { onMount } from "svelte";
  import "../styles/index.css";
  import "../styles/recipe.css";
  import rawData from "$lib/assets/data.json";
  import { ImageMap } from "$lib/assets/imageMap";

  interface Dish {
    name: string;
    categoryName: string;
    img: string;
    uniqueKey: number;
  }

  interface Recipe {
    ingredients: string[];
    steps: string[];
    tips: string[];
    cookTime: string;
  }

  let buttonEl: HTMLButtonElement | null = null;
  let rolling = false;
  let allDishes: Dish[] = [];
  let visibleCards: Dish[] = [];
  let idCounter = 0;
  let transitionDuration = 300;

  let showRecipe = false;
  let selectedDish: Dish | null = null;
  let recipe: Recipe | null = null;
  let loadingRecipe = false;

  onMount(() => {
    if (buttonEl) {
      buttonEl.classList.add("animate", "active");
      setTimeout(() => buttonEl?.classList.remove("animate"), 1000);
      setTimeout(() => buttonEl?.classList.remove("active"), 2000);
    }

    (rawData.menu as any[]).forEach((category) => {
      const imgUrl = ImageMap[category.img] || "/fallback.jpg";
      category.items.forEach((itemName: string) => {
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
      if (steps < 5) speed -= 40;
      else if (steps >= 5 && steps < 30) speed = minSpeed;
      else { speed += 60; if (steps > 38) speed += 150; }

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
    return index === 0 ? 'pos-left' : index === 1 ? 'pos-center' : 'pos-right';
  }

  async function fetchRecipe(dishName: string) {
    loadingRecipe = true;
    try {
      let meal = null;

      // 1. 精确搜索
      let res = await fetch(`https://www.themealdb.com/api/json/v1/1/search.php?s=${encodeURIComponent(dishName)}`);
      let data = await res.json();
      meal = data.meals?.[0];

      // 2. 没找到 → 关键词搜索（取最后两个词）
      if (!meal && dishName.split(' ').length > 1) {
        const keywords = dishName.split(' ').slice(-2).join(' ');
        res = await fetch(`https://www.themealdb.com/api/json/v1/1/search.php?s=${encodeURIComponent(keywords)}`);
        data = await res.json();
        meal = data.meals?.[0];
      }

      // 3. 还是没找到 → 根据关键词选类别
      if (!meal) {
        let category = 'Chicken';
        const lower = dishName.toLowerCase();
        if (lower.includes('beef') || lower.includes('steak')) category = 'Beef';
        else if (lower.includes('pork') || lower.includes('bacon')) category = 'Pork';
        else if (lower.includes('fish') || lower.includes('salmon') || lower.includes('tuna')) category = 'Seafood';
        else if (lower.includes('pasta') || lower.includes('pizza') || lower.includes('spaghetti')) category = 'Pasta';
        else if (lower.includes('dessert') || lower.includes('cake') || lower.includes('chocolate')) category = 'Dessert';

        res = await fetch(`https://www.themealdb.com/api/json/v1/1/filter.php?c=${category}`);
        data = await res.json();
        const list = data.meals || [];
        if (list.length > 0) {
          const randomItem = list[Math.floor(Math.random() * list.length)];
          res = await fetch(`https://www.themealdb.com/api/json/v1/1/lookup.php?i=${randomItem.idMeal}`);
          const detail = await res.json();
          meal = detail.meals?.[0];
        }
      }

      // 4. 最终 fallback：随机一道
      if (!meal) {
        res = await fetch("https://www.themealdb.com/api/json/v1/1/random.php");
        data = await res.json();
        meal = data.meals?.[0];
      }

      if (!meal) throw new Error("No data");

      // 统一食材列表
      const ingredients: string[] = [];
      for (let i = 1; i <= 20; i++) {
        const ing = meal[`strIngredient${i}`]?.trim();
        const mea = meal[`strMeasure${i}`]?.trim() || 'as needed';
        if (ing) ingredients.push(`${ing} ${mea}`);
      }

      // 时间随机变化
      const prep = Math.floor(Math.random() * 15) + 5;
      const cook = Math.floor(Math.random() * 30) + 15;
      const totalTime = `${prep + cook} minutes`;

      // 步骤彻底清洗
      const rawText = meal.strInstructions || "";
      const cleanSteps = rawText
        .replace(/\r\n/g, '\n')
        .split('\n')
        .flatMap((line: string) => line.split(/[.!?]/))
        .map((s: string) => s
          .replace(/^(step\s*\d+[\.:]?\s*)/i, '')
          .replace(/^\d+[\.\)\s-]*/g, '')
          .replace(/^\s*[-–—•]\s*/, '')
          .trim()
        )
        .filter((s: string) => s.length > 5)
        .map((s: string) => s.charAt(0).toUpperCase() + s.slice(1) + '.');

      const tips = (meal.strTags || "Delicious,Quick,Easy").split(',').slice(0, 4);

      recipe = {
        ingredients: ingredients.length ? ingredients : ["Various ingredients"],
        steps: cleanSteps.length ? cleanSteps : ["Follow standard cooking steps."],
        tips,
        cookTime: totalTime
      };
    } catch (err) {
      console.error(err);
      recipe = {
        ingredients: ["Network error"],
        steps: ["Please try again later"],
        tips: [],
        cookTime: "Unknown"
      };
    } finally {
      loadingRecipe = false;
    }
  }

  async function handleCardClick(card: Dish, index: number) {
    if (rolling || index !== 1) return;
    selectedDish = card;
    showRecipe = true;
    await fetchRecipe(card.name);
  }

  function closeRecipe() {
    showRecipe = false;
    setTimeout(() => { selectedDish = null; recipe = null; }, 500);
  }

  async function regenerateRecipe() {
    if (selectedDish) await fetchRecipe(selectedDish.name);
  }
</script>

<div class="container" class:hide-main={showRecipe}>
  <button bind:this={buttonEl} class="faq-button" on:click={toggleFAQ}>
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 512">
      <path d="M80 160c0-35.3 28.7-64 64-64h32c35.3 0 64 28.7 64 64v3.6c0 21.8-11.1 42.1-29.4 53.8l-42.2 27.1c-25.2 16.2-40.4 44.1-40.4 74V320c0 17.7 14.3 32 32 32s32-14.3 32-32v-1.4c0-8.2 4.2-15.8 11-20.2l42.2-27.1c36.6-23.6 58.8-64.1 58.8-107.7V160c0-70.7-57.3-128-128-128H144C73.3 32 16 89.3 16 160c0 17.7 14.3 32 32 32s32-14.3 32-32zm80 320a40 40 0 1 0 0-80 40 40 0 1 0 0 80z"/>
    </svg>
    <span class="tooltip">Today's food?</span>
  </button>

  <div class="card-stage">
    {#each visibleCards as card, i (card.uniqueKey)}
      <div 
        class="card {getPosClass(i)}" 
        class:clickable={i === 1 && !rolling}
        style="transition-duration: {transitionDuration}ms;"
        on:click={() => handleCardClick(card, i)}
        on:keydown={e => (e.key === 'Enter' || e.key === ' ') && !rolling && i === 1 && handleCardClick(card, i)}
        
        role="button" 
        tabindex={i === 1 && !rolling ? 0 : -1}
      >
        <div class="card-photo"><img src={card.img} alt={card.name} loading="lazy"></div>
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
    on:keydown={e => (e.key === 'Enter' || e.key === ' ') && !rolling && startRoll()}
    role="button" 
    tabindex="0"
  >
    {rolling ? 'Spinning...' : 'Pick for me!'}
  </div>
</div>

{#if showRecipe && selectedDish}
  <div class="recipe-overlay" class:show={showRecipe}>
    <div class="recipe-container">
      <button class="back-btn" on:click={closeRecipe}>← Back</button>

      <div class="recipe-content">
        <div class="recipe-header">
          <img src={selectedDish.img} alt={selectedDish.name} class="recipe-image">
          <div class="recipe-title-group">
            <span class="recipe-category">{selectedDish.categoryName}</span>
            <h1 class="recipe-dish-name">{selectedDish.name}</h1>
          </div>
        </div>

        {#if loadingRecipe}
          <div class="loading-state">
            <div class="spinner"></div>
            <p>Loading recipe...</p>
          </div>
        {:else if recipe}
          <div class="recipe-details">
            <div class="cook-time">Time: {recipe.cookTime}</div>

            <div class="recipe-section">
              <h2 class="section-title">Ingredients</h2>
              <div class="ingredients-single">
                <ul>
                  {#each recipe.ingredients as item}
                    <li>{item}</li>
                  {/each}
                </ul>
              </div>
            </div>

            <div class="recipe-section">
              <h2 class="section-title">Steps</h2>
              <div class="steps-list">
                {#each recipe.steps as step, i}
                  <div class="step-item">
                    <div class="step-number">{i + 1}</div>
                    <p class="step-text">{step}</p>
                  </div>
                {/each}
              </div>
            </div>

            {#if recipe.tips.length}
              <div class="recipe-section">
                <h2 class="section-title">Tips</h2>
                <div class="tips-box">
                  {#each recipe.tips as tip}
                    <p class="tip-item">✨ {tip}</p>
                  {/each}
                </div>
              </div>
            {/if}

            <button class="regenerate-btn" on:click={regenerateRecipe}>
              Another one
            </button>
          </div>
        {/if}
      </div>
    </div>
  </div>
{/if}

<style lang="css">
  .ingredients-single ul {
    columns: 2;
    column-gap: 2rem;
    list-style: disc inside;
    padding-left: 1rem;
  }

  @media (max-width: 640px) {
    .ingredients-single ul {
      columns: 1;
    }
  }
</style>