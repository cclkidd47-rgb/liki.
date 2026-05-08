<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Liki - Crie Seu Sans</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css">
  <style>
    body { font-family: 'Courier New', monospace; background: #0a0a0a; color: #ddd; }
    .glitch { animation: glitch 1s linear infinite; }
    @keyframes glitch {
      2%, 64% { transform: translate(2px,0) skew(0deg); }
      4%, 60% { transform: translate(-2px,0) skew(0deg); }
      62% { transform: translate(0,0) skew(5deg); }
    }
    .sans-card { transition: all 0.3s; }
    .sans-card:hover { transform: scale(1.05) rotate(1deg); filter: brightness(1.2); }
  </style>
</head>
<body class="min-h-screen bg-zinc-950 text-zinc-200">
  <!-- NAVBAR -->
  <nav class="border-b border-zinc-800 bg-black/80 backdrop-blur-md fixed w-full z-50">
    <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 bg-blue-600 rounded-full flex items-center justify-center text-2xl font-bold border-2 border-white">L</div>
        <h1 class="text-3xl font-bold tracking-tighter glitch">LIKI</h1>
      </div>
      <div class="flex gap-8 text-lg">
        <a href="#" onclick="showSection('home')" class="hover:text-blue-400 transition">Home</a>
        <a href="#" onclick="showSection('edit')" class="hover:text-blue-400 transition">Editar / Criar</a>
        <a href="#" onclick="showSection('gallery')" class="hover:text-blue-400 transition">Personagens</a>
        <a href="#" onclick="showSection('profiles')" class="hover:text-blue-400 transition">Perfis</a>
      </div>
      <button onclick="createProfile()" class="bg-white text-black px-5 py-2 rounded-full font-bold hover:bg-blue-400 transition">Meu Perfil</button>
    </div>
  </nav>

  <div class="pt-20 max-w-7xl mx-auto px-6">

    <!-- HOME -->
    <div id="home" class="section">
      <div class="text-center py-20">
        <h1 class="text-7xl font-bold mb-4">Crie seu próprio <span class="text-blue-500">Sans</span>.</h1>
        <p class="text-2xl text-zinc-400">Grátis. Sem restrição. Sem censura. Bem-vindo ao Liki.</p>
        <button onclick="showSection('edit')" class="mt-10 bg-blue-600 hover:bg-blue-500 px-10 py-4 text-xl rounded-xl font-bold transition">CRIAR AGORA</button>
      </div>
      <img src="https://i.imgur.com/placeholder.png" alt="Seu Error403" class="mx-auto rounded-2xl border border-zinc-700"> <!-- Troca pela sua imagem -->
    </div>

    <!-- EDITAR / CRIAR -->
    <div id="edit" class="section hidden">
      <h2 class="text-4xl font-bold mb-8">Editor de Sans</h2>
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-10">
        <form id="charForm" class="space-y-6">
          <input type="text" id="name" placeholder="Nome do Sans" class="w-full bg-zinc-900 border border-zinc-700 p-4 rounded-xl text-xl">
          <input type="text" id="author" value="StunnedShark827" placeholder="Autor" class="w-full bg-zinc-900 border border-zinc-700 p-4 rounded-xl">
          <textarea id="bio" placeholder="Descrição / Lore" rows="6" class="w-full bg-zinc-900 border border-zinc-700 p-4 rounded-xl"></textarea>
          
          <div>
            <label class="block mb-2">Foto / Sprite (URL)</label>
            <input type="text" id="image" placeholder="https://..." class="w-full bg-zinc-900 border border-zinc-700 p-4 rounded-xl">
          </div>

          <button type="button" onclick="saveCharacter()" class="w-full bg-green-600 hover:bg-green-500 py-6 text-2xl rounded-2xl font-bold">SALVAR PERSONAGEM</button>
        </form>

        <div class="bg-zinc-900 border border-zinc-700 rounded-3xl p-8">
          <h3 class="text-2xl mb-4">Preview</h3>
          <div id="preview" class="text-center"></div>
        </div>
      </div>
    </div>

    <!-- GALERIA -->
    <div id="gallery" class="section hidden">
      <div class="flex justify-between items-center mb-8">
        <h2 class="text-4xl font-bold">Personagens da Comunidade</h2>
        <input id="search" type="text" placeholder="Pesquisar Sans..." onkeyup="filterCharacters()" class="bg-zinc-900 border border-zinc-700 px-6 py-3 rounded-full w-96">
      </div>
      <div id="charactersGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6"></div>
    </div>

    <!-- SEU ERROR403!SANS -->
    <div class="my-20 border border-blue-900/50 rounded-3xl p-10 bg-zinc-950">
      <div class="flex gap-8">
        <img src="https://i.imgur.com/SeuError403.png" class="w-64 h-64 object-contain rounded-2xl border-4 border-blue-600" alt="Error403!Sans"> <!-- Troca URL -->
        <div>
          <span class="bg-red-600 text-white px-4 py-1 rounded-full text-sm">DONO DO LIKI</span>
          <h2 class="text-5xl font-bold mt-4">Error403!Sans</h2>
          <p class="text-blue-400 text-xl">Guardião do Núcleo 404</p>
          <div class="mt-6 text-zinc-400 leading-relaxed">
            <!-- Coloca aqui toda a lore que você passou -->
            <p><strong>Poder principal:</strong> GOD RAY • OS SO DO ERROR-VOID • B.U.T.T.E.R.F.L.Y403 • D.E.S.T.R.U.I.R</p>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    let characters = JSON.parse(localStorage.getItem('liki_chars')) || [];

    function saveCharacter() {
      const char = {
        id: Date.now(),
        name: document.getElementById('name').value || "Unnamed Sans",
        author: document.getElementById('author').value,
        image: document.getElementById('image').value || "https://via.placeholder.com/300x300/111/fff?text=SANS",
        bio: document.getElementById('bio').value
      };
      characters.unshift(char);
      localStorage.setItem('liki_chars', JSON.stringify(characters));
      alert("✅ Personagem salvo! Aparece na galeria agora.");
      showSection('gallery');
      renderCharacters();
    }

    function renderCharacters(filtered = null) {
      const grid = document.getElementById('charactersGrid');
      grid.innerHTML = '';
      const toRender = filtered || characters;
      
      toRender.forEach(char => {
        const div = document.createElement('div');
        div.className = "sans-card bg-zinc-900 border border-zinc-800 rounded-2xl overflow-hidden cursor-pointer";
        div.innerHTML = `
          <img src="${char.image}" class="w-full h-64 object-cover">
          <div class="p-4">
            <h3 class="text-xl font-bold">${char.name}</h3>
            <p class="text-zinc-500 text-sm">por ${char.author}</p>
          </div>
        `;
        div.onclick = () => alert(`\n${char.name}\n\n${char.bio || "Sem lore ainda."}`);
        grid.appendChild(div);
      });
    }

    function filterCharacters() {
      const term = document.getElementById('search').value.toLowerCase();
      const filtered = characters.filter(c => 
        c.name.toLowerCase().includes(term) || 
        (c.bio && c.bio.toLowerCase().includes(term))
      );
      renderCharacters(filtered);
    }

    function showSection(section) {
      document.querySelectorAll('.section').forEach(s => s.classList.add('hidden'));
      document.getElementById(section).classList.remove('hidden');
      if (section === 'gallery') renderCharacters();
    }

    function createProfile() {
      const name = prompt("Seu nome de usuário no Liki:");
      if (name) alert(`Perfil de ${name} criado. (Futuramente terá página completa)`);
    }

    // Init
    showSection('home');
    renderCharacters();
  </script>
</body>
</html>
