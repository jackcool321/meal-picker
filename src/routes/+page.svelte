<script lang="ts">
  import { onMount } from "svelte";
  import "../styles/index.css";
  import data from "$lib/assets/data.json";

  let buttonEl: HTMLButtonElement | null = null;
  let drumEl: HTMLDivElement | null = null;
  let rolling = false;
  let selectedCategory: string | null = null;

  function showSingleDish(dish: string, finalSlotIndex: number) {
    if (!drumEl) return;
    
    // 先停止旋转动画，确保完全停止
    drumEl.style.transition = 'none';
    // 获取当前旋转角度，确保停在正确位置
    const currentTransform = drumEl.style.transform;
    drumEl.style.transform = currentTransform;
    
    // 等待一帧确保旋转停止
    requestAnimationFrame(() => {
      if (!drumEl) return;
      
      // 让其他菜品淡出，只保留中间的菜品（最终选中的）
      const items = drumEl.querySelectorAll('.drum-item');
      items.forEach((item, index) => {
        if (index === finalSlotIndex) {
          // 保留最终选中的菜品，不设置transform，让它保持在当前位置
          (item as HTMLElement).style.transition = 'opacity 0.6s ease-out';
          (item as HTMLElement).style.opacity = '1';
        } else {
          // 其他菜品淡出
          (item as HTMLElement).style.transition = 'opacity 0.6s ease-out';
          (item as HTMLElement).style.opacity = '0';
        }
      });
      
      // 等待淡出完成后，移除其他菜品并重置位置
      setTimeout(() => {
        if (!drumEl) return;
        const finalItem = items[finalSlotIndex];
        if (finalItem && finalItem.textContent === dish) {
          // 只保留最终选中的菜品
          drumEl.innerHTML = '';
          drumEl.appendChild(finalItem);
          // 重置旋转角度，确保完全停止
          drumEl.style.transition = 'none';
          drumEl.style.transform = 'rotateX(0deg)';
          drumEl.style.opacity = '1';
        }
      }, 600);
    });
  }

  function initDrum() {
    if (!drumEl) return;
    
    const dishes = getCurrentDishes();
    // 初始状态只显示一个随机菜品
    const randomDish = dishes[Math.floor(Math.random() * dishes.length)];
    // 初始状态没有多个菜品，直接显示
    drumEl.innerHTML = '';
    const item = document.createElement('div');
    item.className = 'drum-item';
    item.textContent = randomDish;
    drumEl.appendChild(item);
    drumEl.style.transform = 'rotateX(0deg)';
    drumEl.style.opacity = '1';
  }

  onMount(() => {
    if (buttonEl) {
      buttonEl.classList.add("animate", "active");

      setTimeout(() => {
        buttonEl?.classList.remove("animate");
      }, 1000);

      setTimeout(() => {
        buttonEl?.classList.remove("active");
      }, 2000);
    }
    
    // 延迟初始化滚筒，确保DOM已渲染
    setTimeout(() => {
      initDrum();
    }, 100);
  });

  function toggleFAQ() {
    if (!buttonEl) return;
    buttonEl.classList.add("active", "animate");

    setTimeout(() => {
      buttonEl?.classList.remove("animate");
    }, 1000);

    setTimeout(() => {
      buttonEl?.classList.remove("active");
    }, 2000);
  }

  const allDishes: string[] = data.menu.flatMap(c => c.items);

  function getCurrentDishes(): string[] {
    if (!selectedCategory) {
      return allDishes;
    }
    const category = data.menu.find(c => c.name === selectedCategory);
    return category ? category.items : allDishes;
  }

  function toggleCategory(category: string) {
    if (selectedCategory === category) {
      selectedCategory = null;
    } else {
      selectedCategory = category;
    }
    // 切换类别时重新初始化滚筒
    initDrum();
  }

  function startRoll() {
    if (rolling || !drumEl) return;
    rolling = true;

    const dishes = getCurrentDishes();
    
    // 4个槽位形成圆柱
    const slots = 4;
    const anglePerSlot = 360 / slots;
    
    // 随机选择4个菜品
    const rollList: string[] = [];
    for (let i = 0; i < slots; i++) {
      rollList.push(dishes[Math.floor(Math.random() * dishes.length)]);
    }
    
    // 随机选择最终结果的槽位和菜品
    const finalSlotIndex = Math.floor(Math.random() * slots);
    const finalDish = dishes[Math.floor(Math.random() * dishes.length)];
    rollList[finalSlotIndex] = finalDish;

    // 先淡出当前内容
    drumEl.style.transition = 'opacity 0.2s ease-out';
    drumEl.style.opacity = '0';
    
    setTimeout(() => {
      if (!drumEl) return;
      
      // 清空并填充滚筒（显示所有4个菜品）
      drumEl.innerHTML = '';
      rollList.forEach((dish, index) => {
        const item = document.createElement('div');
        item.className = 'drum-item';
        item.textContent = dish;
        drumEl!.appendChild(item);
      });

      // 计算旋转：多转几圈 + 停在最终位置（正面显示）
      const extraSpins = 5;
      const totalRotation = 360 * extraSpins + (finalSlotIndex * anglePerSlot);
      
      // 重置位置
      drumEl.style.transition = 'none';
      drumEl.style.transform = 'rotateX(0deg)';
      drumEl.style.opacity = '1';

      // 开始旋转，使用缓动函数让旋转在最后缓慢停下
      setTimeout(() => {
        if (!drumEl) return;
        // 使用 ease-out 缓动函数，让旋转在最后缓慢停下
        drumEl.style.transition = 'transform 3.5s cubic-bezier(0.17, 0.67, 0.12, 0.99)';
        drumEl.style.transform = `rotateX(-${totalRotation}deg)`;
      }, 50);

      // 旋转结束后，让其他菜品消失，只保留中间的
      setTimeout(() => {
        showSingleDish(finalDish, finalSlotIndex);
        setTimeout(() => {
          rolling = false;
        }, 700);
      }, 3600);
    }, 200);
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

  <!-- 类别选择器 -->
  <div class="category-selector">
    {#each data.categories as category}
      <div 
        class="category-chip"
        class:active={selectedCategory === category}
        on:click={() => toggleCategory(category)}
        role="button"
        tabindex="0"
        on:keydown={(e) => (e.key === 'Enter' || e.key === ' ') && toggleCategory(category)}
      >
        {category}
      </div>
    {/each}
  </div>

  <!-- 滚筒容器 -->
  <div class="drum-container">
    <div class="drum-window">
      <div bind:this={drumEl} class="drum-roll"></div>
    </div>
  </div>

  <div 
    class="picker-btn" 
    class:disabled={rolling}
    on:click={() => !rolling && startRoll()}
    role="button"
    tabindex="0"
    on:keydown={(e) => (e.key === 'Enter' || e.key === ' ') && !rolling && startRoll()}
  >
    {rolling ? 'Waiting...' : 'Picker Now'}
  </div>
</div>