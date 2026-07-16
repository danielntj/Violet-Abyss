<script lang="ts">
  export let backgroundImage: string;
  export let alt: string;
  export let showBack: boolean = true;
  export let showNext: boolean = true;
  export let onNavigate: (tela: any) => void;
  export let backDestino: any;
  export let nextDestino: any;

  function handleKey(e: KeyboardEvent, destino: any) {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      onNavigate(destino);
    }
  }
</script>

<img src={backgroundImage} {alt} class="bg" />

{#if showBack}
  <img
    src="/images/back.png"
    alt="Voltar"
    class="corner-btn back"
    tabindex="0"
    on:click={() => onNavigate(backDestino)}
    on:keydown={(e) => handleKey(e, backDestino)}
  />
{/if}

{#if showNext}
  <img
    src="/images/next.png"
    alt="Próxima"
    class="corner-btn next"
    tabindex="0"
    on:click={() => onNavigate(nextDestino)}
    on:keydown={(e) => handleKey(e, nextDestino)}
  />
{/if}
