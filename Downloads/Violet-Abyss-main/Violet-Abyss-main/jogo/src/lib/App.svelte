<script lang="ts">
  import './styles/style.css';
  import { fade } from 'svelte/transition';

  type Opcao = {
    label: string;
    next: string;
    honorDelta?: number;
  };

  type FluxoCena = {
    tipo: 'leitura' | 'escolha2' | 'escolha3' | 'mortal';
    next?: string;
    escolhas?: Opcao[];
  };

  // Nomes dos arquivos idênticos para as pastas pt-br e en
 // Nomes dos arquivos idênticos para as pastas pt-br e en
  const cenas: Record<string, string> = {
    'Desktop - Tela inicial': 'Desktop - Tela inicial.png',
    'Desktop - sobre.1': 'Desktop - sobre.1.png',
    'Desktop - sobre.2': 'Desktop - sobre.2.png',
    'Desktop - sobre.3': 'Desktop - sobre.3.png',
    'Desktop - sobre.4': 'Desktop - sobre.4.png',
    'Desktop - 1': 'Desktop - 1.png',
    'Desktop - 2': 'Desktop - 2.png',
    'Desktop - 3': 'Desktop - 3.png',
    'Desktop - 4': 'Desktop - 4.png',
    'Desktop - 5': 'Desktop - 5.png',
    'Desktop - 6.1': 'Desktop - 6.1.png',
    'Desktop - 6.2': 'Desktop - 6.2.png',
    'Desktop - 7.1': 'Desktop - 7.1.png',
    'Desktop - 7.2': 'desktop - 7.2.png',
    'Desktop - 8.1': 'Desktop - 8.1.png',
    'Desktop - 8.2': 'Desktop - 8.2.png', // Adicionado mapeamento correto
    'Desktop - 9.1': 'Desktop - 9.1.png', // Adicionado mapeamento correto
    'Desktop - 9.2': 'Desktop - 9.2.png', // Adicionado mapeamento correto
    'Desktop - 10': 'Desktop - 10.png',
    'Desktop - 11': 'Desktop - 11.png',
    'Desktop - 12': 'Desktop - 12.png',
    'Desktop - 13': 'Desktop - 13.png',
    'Desktop - 14': 'Desktop - 14.png',
    'Desktop - 14b': 'Desktop - 14b.png',
    'Desktop - 15': 'Desktop - 15.png',
    'Desktop - 16.1': 'Desktop - 16.1.png',
    'Desktop - 16.2': 'Desktop - 16.2.png',
    'Desktop - 17': 'Desktop - 17.png',
    'Desktop - 18': 'Desktop - 18.png',
    'Desktop - 19': 'Desktop - 19.png',
    'Desktop - 20': 'Desktop - 20.png',
    'Desktop - 21': 'Desktop - 21.png',
    'Desktop - 22': 'Desktop - 22.png',
    'Desktop - 23': 'Desktop - 23.png',
    'Desktop - 24': 'Desktop - 24.png',
    'Desktop - 25': 'Desktop - 25.png',
    'Desktop - 26': 'Desktop - 26.png',
    'Desktop - 28': 'Desktop - 28.png',
    'Desktop - 29': 'Desktop - 29.png',
    'Desktop - 30': 'Desktop - 30.png',
    'Desktop - 31': 'Desktop - 31.png',
    'Desktop - 32': 'Desktop - 32.png',
    'Desktop - 33': 'Desktop - 33.png',
    'Desktop - 34': 'Desktop - 34.png',
    'Desktop - 35': 'Desktop - 35.png',
    'Desktop - Honra': 'Desktop - Honra.png',
    'Desktop - Perda': 'Desktop - Perda.png',
    morte: 'morte.png',
    morreu: 'morreu.png'
  };

  const fluxo: Record<string, FluxoCena> = {
    'Desktop - 1': { tipo: 'leitura', next: 'Desktop - 2' },
    'Desktop - 2': {
      tipo: 'escolha2',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 3' },
        { label: 'Baixo', next: 'Desktop - 3' }
      ]
    },
    'Desktop - 3': { tipo: 'leitura', next: 'Desktop - 4' },
    'Desktop - 4': { tipo: 'leitura', next: 'Desktop - 5' },
    'Desktop - 5': {
      tipo: 'escolha3',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 6.1' },
        { label: 'Meio', next: 'Desktop - 6.1' },
        { label: 'Baixo', next: 'Desktop - 6.2' }
      ]
    },
    // --- ROTA DE HONRA (A) ---
    'Desktop - 6.1': {
      tipo: 'escolha2',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 7.1' },
        { label: 'Baixo', next: 'Desktop - 7.1' }
      ]
    },
    'Desktop - 7.1': {
      tipo: 'escolha2',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 8.1' },
        { label: 'Baixo', next: 'Desktop - 8.1' }
      ]
    },
    'Desktop - 8.1': { tipo: 'leitura', next: 'Desktop - 9.1' },
    'Desktop - 9.1': { tipo: 'leitura', next: 'Desktop - 10' },

    // --- ROTA DE PERDA (B) ---
    'Desktop - 6.2': {
      tipo: 'escolha2',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 7.2' },
        { label: 'Baixo', next: 'Desktop - 7.2' }
      ]
    },
    'Desktop - 7.2': {
      tipo: 'escolha2',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 8.2' },
        { label: 'Baixo', next: 'Desktop - 8.2' }
      ]
    },
    'Desktop - 8.2': { tipo: 'leitura', next: 'Desktop - 9.2' },
    'Desktop - 9.2': { tipo: 'leitura', next: 'Desktop - 10' },

    // --- FLUXO UNIFICADO NOVAMENTE ---
    'Desktop - 10': { tipo: 'leitura', next: 'Desktop - 11' },
    'Desktop - 11': { tipo: 'leitura', next: 'Desktop - 12' },
    'Desktop - 12': { tipo: 'leitura', next: 'Desktop - 13' },
    'Desktop - 13': { tipo: 'leitura', next: 'Desktop - 14' },
    'Desktop - 14': { tipo: 'leitura', next: 'Desktop - 14b' },
    'Desktop - 14b': {
      tipo: 'escolha2',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 15' },
        { label: 'Baixo', next: 'Desktop - 15' }
      ]
    },
    'Desktop - 15': {
      tipo: 'escolha2',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 16.1' },
        { label: 'Baixo', next: 'Desktop - 16.2' }
      ]
    },
    'Desktop - 16.1': { tipo: 'leitura', next: 'Desktop - 17' },
    'Desktop - 16.2': { tipo: 'leitura', next: 'Desktop - 17' },
    'Desktop - 17': {
      tipo: 'escolha2',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 18' },
        { label: 'Baixo', next: 'Desktop - 18' }
      ]
    },
    'Desktop - 18': { tipo: 'leitura', next: 'Desktop - 19' },
    'Desktop - 19': { tipo: 'leitura', next: 'Desktop - 20' },
    'Desktop - 20': {
      tipo: 'escolha2',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 21' },
        { label: 'Baixo', next: 'Desktop - 21' }
      ]
    },
    'Desktop - 21': { tipo: 'leitura', next: 'Desktop - 22' },
    'Desktop - 22': {
      tipo: 'mortal',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 23' },
        { label: 'Meio', next: 'morte' },
        { label: 'Baixo', next: 'morte' }
      ]
    },
    'Desktop - 23': {
      tipo: 'mortal',
      escolhas: [
        { label: 'Cima', next: 'morte' },
        { label: 'Meio', next: 'morte' },
        { label: 'Baixo', next: 'Desktop - 24' }
      ]
    },
    'Desktop - 24': {
      tipo: 'mortal',
      escolhas: [
        { label: 'Cima', next: 'morte' },
        { label: 'Meio', next: 'Desktop - 25' },
        { label: 'Baixo', next: 'morte' }
      ]
    },
    'Desktop - 25': { tipo: 'leitura', next: 'Desktop - 26' },
    'Desktop - 26': {
      tipo: 'mortal',
      escolhas: [
        { label: 'Cima', next: 'morreu' },
        { label: 'Meio', next: 'Desktop - 28' },
        { label: 'Baixo', next: 'morreu' }
      ]
    },
    'Desktop - 28': {
      tipo: 'mortal',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 29' },
        { label: 'Meio', next: 'morreu' },
        { label: 'Baixo', next: 'morreu' }
      ]
    },
    'Desktop - 29': { tipo: 'leitura', next: 'Desktop - 30' },
    'Desktop - 30': { tipo: 'leitura', next: 'Desktop - 31' },
    'Desktop - 31': { tipo: 'leitura', next: 'Desktop - 32' },
    'Desktop - 32': {
      tipo: 'escolha2',
      escolhas: [
        { label: 'Cima', next: 'Desktop - 33' },
        { label: 'Baixo', next: 'Desktop - 33' }
      ]
    },
    'Desktop - 33': { tipo: 'leitura', next: 'Desktop - 34' },
    'Desktop - 34': { tipo: 'leitura', next: 'Desktop - 35' },
    'Desktop - 35': { tipo: 'leitura' },
    'Desktop - Honra': { tipo: 'leitura', next: 'Desktop - Tela inicial' },
    'Desktop - Perda': { tipo: 'leitura', next: 'Desktop - Tela inicial' },
    morte: { tipo: 'leitura' },
    morreu: { tipo: 'leitura' }
  };

  let idioma = 'pt-br'; // Define o idioma padrão
  let cenaAtual = 'Desktop - Tela inicial';
  let honra = 50;
  let playerHP = 3;
  let bossHP = 3;
  let statusMensagem = "O Espectro surge das sombras! O que você vai fazer?";
  let cenaDef: FluxoCena;
  let mostrarMenuConfig = false;

  $: cenaDef = fluxo[cenaAtual] ?? { tipo: 'leitura' };
  $: jogoEncerrado = cenaAtual === 'morte' || cenaAtual === 'morreu';

  $: exibirBotaoConfig = cenaAtual !== 'Desktop - Tela inicial' && 
                          !cenaAtual.startsWith('Desktop - sobre.') && 
                          cenaAtual !== 'Desktop - Honra' && 
                          cenaAtual !== 'Desktop - Perda' &&
                          !jogoEncerrado;

  $: logCombate = idioma === 'pt-br' 
    ? `[ VOCÊ: ${playerHP > 0 ? "❤️".repeat(playerHP) : "💀"}   |   ESPECTRO: ${bossHP > 0 ? "💜".repeat(bossHP) : "💀"} ]\n\n${statusMensagem}`
    : `[ YOU: ${playerHP > 0 ? "❤️".repeat(playerHP) : "💀"}   |   SPECTER: ${bossHP > 0 ? "💜".repeat(bossHP) : "💀"} ]\n\n${statusMensagem}`;

  // Busca a imagem na pasta certa
  function obterCaminhoImagem(cena: string): string {
    const nomeArquivo = cenas[cena];
    if (!nomeArquivo) return '';
    return `/images/${idioma}/${nomeArquivo}`;
  }

  function alternarIdioma() {
    idioma = idioma === 'pt-br' ? 'en' : 'pt-br';
    
    if (cenaAtual === 'Desktop - 35') {
      statusMensagem = idioma === 'pt-br' 
        ? "O Espectro surge das sombras! O que você vai fazer?" 
        : "The Specter emerges from the shadows! What will you do?";
    }
  }

  function resetarBatalha() {
    playerHP = 3;
    bossHP = 3;
    statusMensagem = idioma === 'pt-br' 
      ? "O Espectro surge das sombras! O que você vai fazer?" 
      : "The Specter emerges from the shadows! What will you do?";
  }

  function avancarCena() {
    if (cenaDef.next) {
      if (cenaDef.next === 'Desktop - Tela inicial') {
        voltarAoMenu();
      } else {
        cenaAtual = cenaDef.next;
      }
    }
  }

  function escolherOpcao(opcao: any) {
    if (cenaDef && cenaDef.escolhas) {
      const indice = cenaDef.escolhas.indexOf(opcao);

      if (cenaDef.tipo === 'escolha2') {
        if (indice === 0) honra += 10;
        else if (indice === 1) honra -= 10;
      } else if (cenaDef.tipo === 'escolha3') {
        if (indice === 0 || indice === 1) honra += 10;
        else if (indice === 2) honra -= 10;
      }
    }
    cenaAtual = opacityToNext(opcao.next);
  }

  function opacityToNext(nextPath: string) {
    return nextPath;
  }

  function iniciarJogo() {
    honra = 50;
    resetarBatalha();
    cenaAtual = 'Desktop - 1';
  }

  function abrirSobre() {
    cenaAtual = 'Desktop - sobre.1';
  }

  function avancarSobre() {
    if (cenaAtual === 'Desktop - sobre.1') {
      cenaAtual = 'Desktop - sobre.2';
    } else if (cenaAtual === 'Desktop - sobre.2') {
      cenaAtual = 'Desktop - sobre.3';
    } else if (cenaAtual === 'Desktop - sobre.3') {
      cenaAtual = 'Desktop - sobre.4';
    } else {
      cenaAtual = 'Desktop - Tela inicial';
    }
  }

  function voltarSobre() {
    if (cenaAtual === 'Desktop - sobre.2') {
      cenaAtual = 'Desktop - sobre.1';
    } else if (cenaAtual === 'Desktop - sobre.3') {
      cenaAtual = 'Desktop - sobre.2';
    } else {
      cenaAtual = 'Desktop - Tela inicial';
    }
  }

  function voltarAoMenu() {
    honra = 50;
    resetarBatalha();
    mostrarMenuConfig = false;
    cenaAtual = 'Desktop - Tela inicial';
  }

  function tentarNovamenteMorte() {
    if (bossHP < 3 || playerHP <= 0) {
      resetarBatalha();
      cenaAtual = 'Desktop - 35';
    } else {
      cenaAtual = 'Desktop - 22';
    }
  }

  function tentarNovamenteMorreu() {
    cenaAtual = 'Desktop - 26';
  }

  function verificarFimDeBatalha() {
    if (playerHP <= 0) {
      cenaAtual = 'Desktop - Perda'; 
    } else if (bossHP <= 0) {
      cenaAtual = 'Desktop - Honra'; 
    }
  }

  function atacarBoss() {
    bossHP -= 1;
    playerHP -= 1;
    statusMensagem = idioma === 'pt-br' 
      ? "Você ataca com a espada! O Espectro revida com as correntes sombrias!" 
      : "You attack with your sword! The Specter strikes back with dark chains!";
    verificarFimDeBatalha();
  }

  function defenderBoss() {
    statusMensagem = idioma === 'pt-br' 
      ? "Você levanta o escudo e bloqueia o ataque do Espectro perfeitamente!" 
      : "You raise your shield and block the Specter's attack perfectly!";
  }
  
  function ataqueDeHonra() {
    if (honra >= 60) {
      statusMensagem = idioma === 'pt-br' 
        ? "Sua honra ilumina a lâmina! Um golpe crítico devastador atinge o Espectro!" 
        : "Your honor illuminates the blade! A devastating critical hit strikes the Specter!";
      bossHP -= 2;
      verificarFimDeBatalha();
    } else {
      statusMensagem = idioma === 'pt-br' 
        ? "Você tenta canalizar a Luz, mas sua Honra é fraca demais. O Espectro se aproveita e te ataca!" 
        : "You try to channel the Light, but your Honor is too weak. The Specter takes advantage and attacks you!";
      playerHP -= 1;
      verificarFimDeBatalha();
    }
  }
</script>

<div class="container">
  {#key cenaAtual + idioma}
    <img 
      src={obterCaminhoImagem(cenaAtual)} 
      alt={cenaAtual} 
      class="scene-image" 
      transition:fade={{ duration: (cenaAtual === 'morte' || cenaAtual === 'morreu') ? 800 : 150 }} 
    />
  {/key}

  {#if exibirBotaoConfig}
    <button 
      class="btn-config" 
      type="button" 
      aria-label="Configurações" 
      on:click={() => mostrarMenuConfig = true}
    >
      <img src="/images/gear.png" alt="Configuração" />
    </button>
  {/if}

  {#if mostrarMenuConfig}
    <div class="modal-overlay" transition:fade={{ duration: 150 }}>
      <div class="modal-container-arte">
       
        <img src="/images/{idioma}/config.png" alt="Menu de Configurações" class="modal-background-image" />
        
        <button 
          class="hit-area-modal btn-modal-sair" 
          type="button" 
          aria-label="Sair Agora" 
          on:click={voltarAoMenu}
        ></button>

        <button 
          class="hit-area-modal btn-modal-voltar" 
          type="button" 
          aria-label="Voltar para o Jogo" 
          on:click={() => mostrarMenuConfig = false}
        ></button>

       
        <button 
          class="hit-area-modal btn-modal-idioma" 
          type="button" 
          aria-label="Mudar Idioma" 
          on:click={alternarIdioma}
        ></button>
      </div>
    </div>
  {/if}

  {#if cenaAtual === 'Desktop - Tela inicial'}
    <button class="hit-area btn-menu-jogar" type="button" aria-label="Jogar" on:click={iniciarJogo}></button>
    <button class="hit-area btn-menu-sobre" type="button" aria-label="Sobre" on:click={abrirSobre}></button>
    
    <!-- Botão de alternar idioma na Tela Inicial -->
    <button class="hit-area btn-menu-idioma" type="button" aria-label="Mudar Idioma" on:click={alternarIdioma}></button>

  {:else if cenaAtual.startsWith('Desktop - sobre.')}
    <button class="hit-area btn-sobre-avancar" type="button" aria-label="Avançar" on:click={avancarSobre}></button>
    {#if cenaAtual !== 'Desktop - sobre.4'}
      <button class="hit-area btn-sobre-voltar" type="button" aria-label="Voltar" on:click={voltarSobre}></button>
    {/if}

  {:else}
    {#if jogoEncerrado}
      <div class="overlay">
        {#if cenaAtual === 'morte'}
          <button class="hit-area top-left" type="button" aria-label="Voltar ao menu" on:click={voltarAoMenu} />
          <button class="hit-area bottom-center" type="button" aria-label="Tentar novamente" on:click={tentarNovamenteMorte} />
        {:else}
          <button class="hit-area morreu-top" type="button" aria-label="Tentar novamente" on:click={tentarNovamenteMorreu} />
          <button class="hit-area morreu-bottom" type="button" aria-label="Voltar ao menu" on:click={voltarAoMenu} />
        {/if}
      </div>

    {:else if cenaAtual === 'Desktop - 35'}
      <div class="battle-ui">
        <p class="battle-log">{logCombate}</p>
        <div class="battle-actions">
          <button class="btn-battle" type="button" on:click={atacarBoss}>
            {idioma === 'pt-br' ? '⚔️ Atacar' : '⚔️ Attack'}
          </button>
          <button class="btn-battle" type="button" on:click={defenderBoss}>
            {idioma === 'pt-br' ? '🛡️ Defender' : '🛡️ Defend'}
          </button>
          <button class="btn-battle btn-honra" type="button" on:click={ataqueDeHonra}>
            {idioma === 'pt-br' ? '✨ Poder da Honra' : '✨ Power of Honor'}
          </button>
        </div>
      </div>

    {:else if cenaDef.tipo === 'leitura'}
      <button class="dialog-zone" type="button" aria-label="Avançar cena" on:click={avancarCena}>
        <span class="sr-only">Avançar cena</span>
      </button>
    {:else}
      <div class="choice-area">
        {#each cenaDef.escolhas ?? [] as opcao}
          <button class="choice-button" type="button" aria-label={opcao.label} on:click={() => escolherOpcao(opcao)}>
            <span class="sr-only">{opcao.label}</span>
          </button>
        {/each}
      </div>
    {/if}
  {/if}
</div>