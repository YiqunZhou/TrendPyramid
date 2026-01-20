<script>
  import { fade, fly } from 'svelte/transition';

  import { onMount } from 'svelte';
  
  let mouseX = 0;
  let mouseY = 0;
  let windowWidth = 1000; // Default fallback
  let windowHeight = 800;

  // Enhance categories with random positions and parallax depth
  // We use a "grid-jitter" approach so they don't all bunch up in one corner
  let scatteredItems = [];

  // --- Data Structure ---
  // Defining colors to match the visual tiers in the mockups approximately.
  const tierColors = {
    survival: ["#D7CCC8", "#D2B48C", "#A1887F", "#6D4C41"],
    stability: ["#B2DFDB", "#7986CB", "#3949AB", "#283593"],
    identity: ["#CE93D8", "#BA68C8", "#6A1B9A", "#4A148C"],
    purpose: ["#F0F4C3", "#AED581", "#558B2F", "#33691E"]
  };

  // Flattened list of categories for easier management
  const categories = [
    // Tier 4: Purpose
    { id: 13, tier: "Purpose", name: "Circular & Regenerative Systems", color: tierColors.purpose[0] },
    { id: 14, tier: "Purpose", name: "Education & Knowledge Systems", color: tierColors.purpose[1] },
    { id: 15, tier: "Purpose", name: "Climate & Environmental Systems A", color: tierColors.purpose[2] },
    { id: 16, tier: "Purpose", name: "Climate & Environmental Systems B", color: tierColors.purpose[3] },
    // Tier 3: Identity
    { id: 9, tier: "Identity", name: "Clothing & Personal Goods A", color: tierColors.identity[0] },
    { id: 10, tier: "Identity", name: "Clothing & Personal Goods B", color: tierColors.identity[1] },
    { id: 11, tier: "Identity", name: "Media, Culture & Content A", color: tierColors.identity[2] },
    { id: 12, tier: "Identity", name: "Media, Culture & Content B", color: tierColors.identity[3] },
    // Tier 2: Stability
    { id: 5, tier: "Stability", name: "Mobility & Transport", color: tierColors.stability[0] },
    { id: 6, tier: "Stability", name: "Infrastructure & Built Systems", color: tierColors.stability[1] },
    { id: 7, tier: "Stability", name: "Supply Chain & Logistics", color: tierColors.stability[2] },
    { id: 8, tier: "Stability", name: "Digital Infrastructure", color: tierColors.stability[3] },
    // Tier 1: Survival
    { id: 1, tier: "Survival", name: "Housing & Shelter", color: tierColors.survival[0] },
    { id: 2, tier: "Survival", name: "Energy & Utilities", color: tierColors.survival[1] },
    { id: 3, tier: "Survival", name: "Food & Nutrition", color: tierColors.survival[2] },
    { id: 4, tier: "Survival", name: "Health & Well-being", color: tierColors.survival[3] },
  ];

  // Helpers to get categories by tier for the pyramid view
  const getTierCats = (tierName) => categories.filter(c => c.tier === tierName);

  // --- State Management ---
  let currentView = 'pyramid'; // Options: 'pyramid', 'category', 'global'
  let selectedCategory = null; // Holds the object of the category active in view 2
  let draggedItem = null;
  let isHoveringDropZone = false;

  // Modal State
  let activeModal = null; // Options: null, 'signal', 'theme', 'trend'
  let modalData = {}; // Content for the modal

  // --- Navigation Actions ---
  function goToGlobalView() { currentView = 'global'; }
  function goToPyramidView() { currentView = 'pyramid'; selectedCategory = null; }
  
  function selectCategory(category) {
    selectedCategory = category;
    currentView = 'category';
  }

  // --- Drag and Drop Handlers ---
  function handleDragStart(event, category) {
    draggedItem = category;
    event.dataTransfer.effectAllowed = 'move';
    // Optional: set a drag image
  }

  function handleDragOver(event) {
    event.preventDefault();
    isHoveringDropZone = true;
    event.dataTransfer.dropEffect = 'move';
  }

  function handleDragLeave(event) {
    isHoveringDropZone = false;
  }

  function handleDrop(event) {
    event.preventDefault();
    isHoveringDropZone = false;
    if (draggedItem) {
      selectCategory(draggedItem);
      draggedItem = null;
    }
  }

  // --- Modal Handlers ---
  function openSignalModal(data) {
    activeModal = 'signal';
    modalData = data || { type: 'Policy', industry: 'Mobility', region: 'EU', desc: 'Short description text' };
  }

  function openThemeModal() {
    activeModal = 'theme';
    modalData = { title: 'Design for Longevity', signals: 3 };
  }

  function openTrendModal() {
    activeModal = 'trend';
  }

  function closeModal() { activeModal = null; }
// Global View Sactter behavior
  function generateScatteredItems() {
    // create a grid of slots (e.g. 5 columns x 4 rows) to spread items out
    const cols = 6;
    const rows = 4;
    const slots = [];
    for(let r=0; r<rows; r++) {
      for(let c=0; c<cols; c++) {
        slots.push({x: c, y: r});
      }
    }
    
    // Shuffle slots
    slots.sort(() => Math.random() - 0.5);

    // Map categories to slots with random jitter
    scatteredItems = categories.map((cat, index) => {
      const slot = slots[index % slots.length];
      
      // Base % position based on slot
      const baseX = (slot.x / cols) * 100;
      const baseY = (slot.y / rows) * 100;

      return {
        ...cat,
        // Add random jitter (offset) within the slot
        left: baseX + Math.random() * 10, 
        top: baseY + Math.random() * 15,
        // Random "depth" for the parallax effect (lower number = moves faster)
        depth: Math.random() * 30 + 20, 
        // Random shape variation
        borderRadius: [
          '50%', '12px', '30% 70% 70% 30% / 30% 30% 70% 70%', '15px'
        ][Math.floor(Math.random() * 4)]
      };
    });
  }

  // Update mouse coordinates for the effect
  function handleGlobalMouseMove(e) {
    // Calculate mouse position relative to center of screen (0,0 is middle)
    mouseX = e.clientX - windowWidth / 2;
    mouseY = e.clientY - windowHeight / 2;
  }

  onMount(() => {
    windowWidth = window.innerWidth;
    windowHeight = window.innerHeight;
    generateScatteredItems();
    
    window.addEventListener('resize', () => {
       windowWidth = window.innerWidth;
       windowHeight = window.innerHeight;
    });
  });

</script>

<main class="app-container">

  {#if currentView === 'pyramid'}
    <section class="view-pyramid" in:fade>
      <div class="nav-controls">
        <button class="nav-btn active">Pyramid view</button>
        <button class="nav-btn" on:click={goToGlobalView}>Global view</button>
        <p class="subtitle-text">How Sustainability Is Reshaping Human Needs</p>
      </div>

      <div class="pyramid-container">
        
        <div class="ethos-text">
          <span class="left-text">ETH</span>
          <span class="right-text">S</span>
        </div>

        <div class="pyramid-wrapper">
           <span class="helper-text">Drag coins in here to explore. <span class="arrow">↘</span></span>

            <svg class="pyramid-svg" viewBox="0 0 1000 800" xmlns="http://www.w3.org/2000/svg">
               
               <path d="M500 140 L150 750 H850 L500 140 Z" 
                     class="triangle-outline" 
                     fill="none" 
                     stroke="black" 
                     stroke-width="8" 
                     stroke-linejoin="round"
               />

               <line x1="420" y1="380" x2="580" y2="380" stroke="black" stroke-width="6" />
               <line x1="335" y1="510" x2="665" y2="510" stroke="black" stroke-width="6" />
               <line x1="250" y1="630" x2="750" y2="630" stroke="black" stroke-width="6" />

               <circle 
                 cx="500" cy="140" r="70" 
                 class="drop-target {isHoveringDropZone ? 'hovered' : ''}"
                 on:dragover={handleDragOver}
                 on:dragleave={handleDragLeave}
                 on:drop={handleDrop}
               />
            </svg>

            <div class="coins-layer">
              
              <div class="tier-row purpose">
                 <span class="tier-label right">Purpose</span>
                {#each getTierCats('Purpose') as cat}
                  <div class="coin" style="background-color: {cat.color}" draggable="true" on:dragstart={(e) => handleDragStart(e, cat)}></div>
                {/each}
              </div>

              <div class="tier-row identity">
                 <span class="tier-label right">Identity</span>
                {#each getTierCats('Identity') as cat}
                  <div class="coin" style="background-color: {cat.color}" draggable="true" on:dragstart={(e) => handleDragStart(e, cat)}></div>
                {/each}
              </div>

              <div class="tier-row stability">
                 <span class="tier-label right">Stability</span>
                {#each getTierCats('Stability') as cat}
                  <div class="coin" style="background-color: {cat.color}" draggable="true" on:dragstart={(e) => handleDragStart(e, cat)}></div>
                {/each}
              </div>

              <div class="tier-row survival">
                <span class="tier-label right">Survival</span>
                {#each getTierCats('Survival') as cat}
                  <div class="coin" style="background-color: {cat.color}" draggable="true" on:dragstart={(e) => handleDragStart(e, cat)}></div>
                {/each}
              </div>
            </div>
          
        </div>
      </div>
    </section>

  {:else if currentView === 'category'}
    <section class="view-category" in:fade>
      
      <div class="category-top-nav">
        <button class="nav-btn" on:click={goToPyramidView}>Back</button>
        {#if selectedCategory}
          <h2 class="category-title">{selectedCategory.name}</h2>
        {/if}
      </div>

      {#if selectedCategory}
      <div class="diagram-container">
        
        <svg class="arrows-overlay" viewBox="0 0 1000 600">
           <defs>
            <marker id="arrowhead" markerWidth="10" markerHeight="7" 
            refX="9" refY="3.5" orient="auto">
              <polygon points="0 0, 10 3.5, 0 7" fill="black" />
            </marker>
          </defs>
          
          <line x1="250" y1="250" x2="410" y2="80" stroke="black" stroke-width="2" marker-end="url(#arrowhead)"/>
          
          <line x1="500" y1="380" x2="500" y2="110" stroke="black" stroke-width="2" marker-end="url(#arrowhead)"/>
          
          <line x1="750" y1="250" x2="590" y2="80" stroke="black" stroke-width="2" marker-end="url(#arrowhead)"/>
        </svg>

        <div class="trend-box-container">
           <div class="trend-box" style="background-color: {selectedCategory.color}80;" on:click={openTrendModal} role="button" tabindex="0">
             Trend
           </div>
        </div>

        <div class="themes-row">
          
          <div class="theme-group">
            <div class="theme-square" style="background-color: {selectedCategory.color}80;" on:click={openThemeModal} role="button" tabindex="0">Theme</div>
            <div class="signals-grid">
               {#each Array(5) as _, i}
                 <div class="signal-square" on:click={() => openSignalModal()} role="button" tabindex="0"></div>
               {/each}
            </div>
          </div>

          <div class="theme-group center-group">
            <div class="theme-square" style="background-color: {selectedCategory.color}80;" on:click={openThemeModal} role="button" tabindex="0">Theme</div>
            <div class="signals-grid">
               {#each Array(6) as _, i}
                 <div class="signal-square" on:click={() => openSignalModal()} role="button" tabindex="0"></div>
               {/each}
            </div>
          </div>

          <div class="theme-group">
            <div class="theme-square" style="background-color: {selectedCategory.color}80;" on:click={openThemeModal} role="button" tabindex="0">Theme</div>
            <div class="signals-grid">
               {#each Array(5) as _, i}
                 <div class="signal-square" on:click={() => openSignalModal()} role="button" tabindex="0"></div>
               {/each}
            </div>
          </div>
        </div>
      </div>
      {/if}
    </section>

{:else if currentView === 'global'}
    <section class="view-global" in:fade on:mousemove={handleGlobalMouseMove}>
      
      <div class="nav-controls" style="pointer-events: none;">
        <button class="nav-btn" on:click={goToPyramidView} style="pointer-events: auto;">Pyramid view</button>
        <button class="nav-btn active" style="pointer-events: auto;">Global view</button>
      </div>
      
      <div class="scatter-container">
        {#each scatteredItems as item}
           <div 
            class="scatter-card" 
            style="
              background-color: {item.color}; 
              top: {item.top}%; 
              left: {item.left}%;
              border-radius: {item.borderRadius};
              transform: translate({mouseX / item.depth}px, {mouseY / item.depth}px);
            "
            on:click={() => openSignalModal({type: item.tier, industry: item.name})}
            role="button" tabindex="0"
            title={item.name}
            >
           </div>
        {/each}
      </div>
    </section>
  {/if}


  {#if activeModal}
    <div class="modal-backdrop" on:click={closeModal} in:fade={{duration: 200}}>
      <div class="modal-container" on:click|stopPropagation transition:fly={{y: 50, duration: 300}}>
        
        {#if activeModal === 'signal'}
          <div class="card signal-card">
            <h3>Signal Card</h3>
            <div class="card-meta">
              <p>Type: {modalData.type}</p>
              <p>Industry: {modalData.industry}</p>
              <p>Region: {modalData.region || 'Global'}</p>
            </div>
            <p class="card-desc">{modalData.desc || 'Short description text placeholder.'}</p>
          </div>

        {:else if activeModal === 'theme'}
          <div class="card theme-card" style="border-color: #FFC107;">
            <div class="theme-card-inner">
               <h3>[ Theme Card ]</h3>
               <h4>{modalData.title}</h4>
               <p>Signals: {modalData.signals}</p>
            </div>
          </div>

        {:else if activeModal === 'trend'}
           <div class="card trend-card" style="border-color: #FF5722;">
             <div class="trend-card-inner">
                <h3>Trend</h3>
                <h2>Circularity as Default Infrastructure</h2>
                
                <div class="trend-section">
                  <h4>[ Evidence ]</h4>
                  <p>Policy | Market | Technology</p>
                </div>
                <hr>
                <div class="trend-section">
                   <h4>[ Trend Description ]</h4>
                   <p>2-3 short paragraphs explaining the trend. This demonstrates how circularity is moving from niche to norm.</p>
                </div>
                <hr>
                 <div class="trend-section">
                   <h4>[ What This Means For You ]</h4>
                </div>
                <hr>
                 <div class="trend-toggle">
                   <h4>[ Toggle ]</h4>
                   <span>(●) Brand / SME</span> <span>(○) Supplier</span>
                </div>

             </div>
          </div>
        {/if}

      </div>
    </div>
  {/if}

</main>


<style>
  /* --- Global & Layout --- */
  :global(body) {
    margin: 0;
    font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
    background-color: #f8f8f8;
    overflow-x: hidden;
  }

  .app-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
    min-height: 100vh;
    box-sizing: border-box;
    position: relative;
  }

  section {
    width: 100%;
    height: 100%;
  }

  /* Buttons */
  .nav-btn {
    background: white;
    border: 2px solid black;
    padding: 10px 20px;
    font-weight: bold;
    cursor: pointer;
    margin-bottom: 10px;
    border-radius: 8px;
  }

  
  .nav-btn.active {
    background: #eee;
  }

  .back-btn {
    position: absolute;
    top: 20px;
    left: 20px;
    z-index: 10;
  }

    .subtitle-text {
    margin-top: 250px;    /* Space between the button and the text */
    font-weight: bold;   /* Make it bold */
    font-size: 24px;     /* Adjust size as needed */
    max-width: 250px;    /* Force it to wrap so it doesn't get too wide */
    line-height: 1.2;    /* Tweak spacing between lines */
    color: #000;
  }

  /* --- View 1: Pyramid Styles --- */
  .view-pyramid {
    display: flex;
    flex-direction: column;
    align-items: center; /* Center everything horizontally */
    position: relative;
    width: 100%;
  }

  .nav-controls {
    position: absolute;
    top: 0;
    left: 0px 
    ;
    display: flex;
    flex-direction: column;
    z-index: 10;
  }

  .pyramid-container {
    position: relative;
    width: 1000px; /* Matches SVG viewbox width */
    height: 800px; /* Matches SVG viewbox height */
    margin-top: 20px;
    display: flex;
    justify-content: center;
    left: 100px;
  }

  /* The Big Background Text "ETH S" */
  .ethos-text {
    position: absolute;
    top: 3%; /* Aligns with the top Circle y=140 roughly */
    width: 100%;
    display: flex;
    justify-content: center;
    font-size: 160px;
    font-weight: bold;
    color: black;
    z-index: 0;
    pointer-events: none; /* Let clicks pass through text */
    letter-spacing: -5px;
  }

/* "ETH": Anchored to the left of the center point */
  .left-text { 
    position: absolute;
    left: 85px;        /* <--- Distance from the Circle to "ETH" */
    top: 0;
    font-size: 160px;
    font-weight: bold;
    letter-spacing: -5px;
    white-space: nowrap; /* Keeps ETH on one line */
  }

  /* "S": Anchored to the right of the center point */
  .right-text { 
    position: absolute;
    right: 300px;         /* <--- Distance from the Circle to "S" */
    top: 0;
    font-size: 160px;
    font-weight: bold;
    letter-spacing: -5px;
  }

  /* Wrapper for SVG and Coins */
  .pyramid-wrapper {
    position: relative;
    width: 1000px;
    height: 800px;
    z-index: 1;
  }

  .helper-text {
    position: absolute;
    top: 30px;
    right: 550px;
    font-weight: bold;
    font-size: 16px;
  }

  .pyramid-svg {
    width: 100%;
    height: 100%;
    position: absolute;
    top: 0;
    left: 0;
    z-index: 0;
    overflow: visible;
  }

  /* The Drop Target Circle */
  .drop-target {
    fill: white;
    stroke: black;
    stroke-width: 8px;
    transition: fill 0.3s, transform 0.3s;
    cursor: pointer;
  }
  .drop-target.hovered {
    fill: #e0e0e0;
    transform: scale(1.1);
    transform-origin: 500px 140px; /* Center of circle */
  }

  /* Coin Layering */
  .coins-layer {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 2; /* On top of SVG */
    display: flex;
    flex-direction: column;
    align-items: center;
    pointer-events: none; /* Crucial: lets drops pass to SVG */
  }

  .coin {
    width: 55px;
    height: 55px;
    border-radius: 50%;
    margin: 0 12px;
    cursor: grab;
    box-shadow: 2px 2px 5px rgba(0,0,0,0.2);
    border: 2px solid rgba(0,0,0,0.1);
    pointer-events: auto; /* Re-enable pointer for coins */
  }
  /* 1. TOP ROW (Purpose) - Usually needs smaller gaps to fit in the tip */
  .tier-row.purpose .coin {
      margin: 0 1px;   /* Change 5px to whatever you want */
  }

  /* 2. SECOND ROW (Identity) */
  .tier-row.identity .coin {
      margin: 0 15px;  /* Change 15px to whatever you want */
  }

  /* 3. THIRD ROW (Stability) */
  .tier-row.stability .coin {
      margin: 0 35px;  /* Change 25px to whatever you want */
  }

  /* 4. BOTTOM ROW (Survival) - Can usually fit wide gaps */
  .tier-row.survival .coin {
      margin: 0 55px;  /* Change 35px to whatever you want */
  }

  .tier-row {
    display: flex;
    justify-content: center;
    align-items: center;
    position: absolute;
    width: 100%;
  }

  .tier-label {
    position: absolute;
    left: 50%;
    margin-left: 360px; /* Push label to right of pyramid */
    font-weight: bold;
    font-size: 16px;
    color: #333;
    text-align: left;
    width: 100px;
  }
  /* Targeting just the Purpose label */
  .tier-row.purpose .tier-label {
      margin-left: 200px; /* Moves just this one further right */
      margin-top: -20px;  /* Moves just this one higher up */
  }
    .tier-row.identity .tier-label {
      margin-left: 250px; /* Moves just this one further right */
      margin-top: -20px;  /* Moves just this one higher up */
  }
      .tier-row.stability .tier-label {
      margin-left: 310px; /* Moves just this one further right */
      margin-top: -20px;  /* Moves just this one higher up */
  }


  /* Specific Positioning to sit on the lines 
     Calculated based on SVG Line Y positions:
     Line 1: y=290
     Line 2: y=440
     Line 3: y=590
     Base:   y=750
  */

  /* Purpose (Top Tier) - Sits on line y=290 */
  .tier-row.purpose { 
    top: 310px; /* 290 - coinHeight(55) - padding */
  }
  
  /* Identity (2nd Tier) - Sits on line y=440 */
  .tier-row.identity { 
    top: 420px; 
  }

  /* Stability (3rd Tier) - Sits on line y=590 */
  .tier-row.stability { 
    top: 550px; 
  }

  /* Survival (Bottom Tier) - Sits on base y=750 */
  .tier-row.survival { 
    top: 660px; 
  }

 /* --- View 2: Category View Styles --- */
  .view-category {
    padding-top: 20px;
    position: relative;
    width: 100%;
  }

  /* Header Container */
  .category-top-nav {
      position: absolute;
      top: 20px;
      left: 40px;
      display: flex;
      align-items: center;
      gap: 20px; /* Space between Back button and Title */
      z-index: 10;
  }

  .category-title {
      font-size: 24px;
      font-weight: normal;
      margin: 0;
      /* Optional: Add background highlight if desired, removed as per request */
      padding: 5px 0; 
  }

  .diagram-container {
      position: relative;
      margin-top: 60px; /* Reduced from previous larger margin */
      height: 600px;
      width: 1000px;
      margin-left: auto;
      margin-right: auto;
  }

  .arrows-overlay {
      position: absolute;
      top: 0; left: 0;
      width: 100%; height: 100%;
      z-index: 0;
      pointer-events: none;
  }

  .trend-box-container {
      display: flex; justify-content: center;
      margin-bottom: 50px; /* Gap between Trend box and Theme boxes */
      position: relative; z-index: 1;
      top: 20px; /* Nudge Trend box down slightly */
  }
  
  .trend-box {
      width: 200px;
      height: 80px;
      display: flex; align-items: center; justify-content: center;
      font-size: 24px;
      font-weight: bold;
      cursor: pointer;
      border: 2px solid transparent;
  }
  .trend-box:hover { border-color: black;}

  .themes-row {
      display: flex;
      justify-content: space-between;
      padding: 0 50px;
      position: relative; z-index: 1;
      /* Removing extra top margin to pull them up */
      margin-top: 0; 
  }

  .theme-group {
      border: 2px solid black;
      border-radius: 20px;
      padding: 30px;
      width: 220px;
      background: white;
      display: flex; flex-direction: column; align-items: flex-start;
      min-height: 250px;
      position: relative;
  }

  /* Adjust positioning of specific groups to match arrows */
  .theme-group:nth-child(1) { top: 0px; } /* Left */
  .theme-group:nth-child(3) { top: 0px; } /* Right */

  .theme-group.center-group {
      position: relative;
      top: 120px; /* Push the center one down so it forms a triangle shape */
  }

  .theme-square {
      padding: 5px 15px;
      font-weight: bold;
      margin-bottom: 20px;
      cursor: pointer;
      border: 2px solid transparent;
  }
  .theme-square:hover { border-color: black; }

  .signals-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 15px;
  }

  .signal-square {
      width: 45px; height: 45px;
      border: 2px solid black;
      border-radius: 12px;
      cursor: pointer;
      background: white;
  }
  .signal-square:hover { background: #eee; }


/* --- View 3: Global View Styles --- */
  .view-global {
      width: 100%;
      height: 100vh;
      position: relative;
      overflow: hidden; /* Prevent scrollbars when items move near edge */
      background-color: #f8f8f8;
  }

  /* We use a container that fills the screen but leaves space for the nav */
  .scatter-container {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
  }
  
  .scatter-card {
      position: absolute;
      width: 60px; 
      height: 60px;
      border: 2px solid rgba(0,0,0,0.5);
      cursor: pointer;
      /* Smooth out the mouse movement so it doesn't look jittery */
      transition: transform 0.1s ease-out, top 0.5s, left 0.5s;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  }
  
  .scatter-card:hover {
      z-index: 10;
      filter: brightness(1.1);
      border-color: black;
      /* Scale up slightly on hover (keeping the translation) */
      scale: 1.2;
  }
  .scatter-square:hover { transform: scale(1.1); }


  /* --- Modal Styles --- */
  .modal-backdrop {
    position: fixed; top: 0; left: 0; width: 100%; height: 100%;
    background: rgba(0,0,0,0.7);
    z-index: 100;
    display: flex; justify-content: center; align-items: center;
  }

  .modal-container {
      background: transparent;
      max-width: 90%;
      max-height: 90vh;
      overflow-y: auto;
  }

  .card {
      background: white;
      padding: 40px;
      border-radius: 30px;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.3);
      /* Default border for generic cards */
      border: 15px solid #ccc; 
  }

  /* Signal Card Specifics */
  .signal-card {
      width: 300px; height: 300px;
      border: none; /* Image 1 has no thick colored border */
      border-radius: 20px;
      display: flex; flex-direction: column; justify-content: center;
      font-family: sans-serif;
  }
  .signal-card h3 { font-size: 28px; margin-bottom: 30px; font-weight: normal;}
  .card-meta { font-size: 20px; line-height: 1.6; margin-bottom: 40px; color: #333;}
  .card-desc { font-size: 24px; color: #555;}

  /* Theme Card Specifics */
  .theme-card {
      width: 400px; height: 400px;
      box-sizing: border-box;
      display: flex; align-items: center; justify-content: center;
  }
  .theme-card-inner {
      font-size: 24px;
  }
  .theme-card h3 { font-weight: normal; color: #666; margin-bottom: 10px; }
  .theme-card h4 { font-size: 32px; margin: 10px 0 30px 0; }

  /* Trend Card Specifics */
  .trend-card {
      width: 600px;
      box-sizing: border-box;
      text-align: center;
      padding: 30px 50px;
  }
  .trend-card h3 { font-weight: normal; color: #666; margin: 0;}
  .trend-card h2 { font-size: 28px; margin: 10px 0 40px 0;}
  
  .trend-section h4 { font-weight: normal; margin-bottom: 10px; }
  .trend-section p { font-size: 18px; color: #333; line-height: 1.5;}
  
  .trend-card hr { border: none; border-top: 2px dashed #ccc; margin: 30px 0;}
  
  .trend-toggle span { margin: 0 15px; font-size: 18px;}

</style>