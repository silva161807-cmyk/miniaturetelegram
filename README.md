<!DOCTYPE html><html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portfólio Profissional</title><style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
}

body {
    background: #0f172a;
    color: #e2e8f0;
}

header {
    background: #020617;
    padding: 20px;
    position: sticky;
    top: 0;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

nav h1 {
    color: #38bdf8;
}

nav ul {
    display: flex;
    list-style: none;
    gap: 20px;
}

nav a {
    color: #e2e8f0;
    text-decoration: none;
}

section {
    padding: 60px 20px;
    max-width: 1000px;
    margin: auto;
}

#sobre {
    text-align: center;
}

#sobre img {
    width: 120px;
    border-radius: 50%;
    margin-bottom: 15px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

.card {
    background: #020617;
    padding: 20px;
    border-radius: 12px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
    background: #1e293b;
}

button {
    margin-top: 10px;
    padding: 10px;
    border: none;
    background: #38bdf8;
    color: black;
    cursor: pointer;
    border-radius: 8px;
}

footer {
    text-align: center;
    padding: 20px;
    background: #020617;
}

@media(max-width:600px){
    nav{
        flex-direction: column;
        gap: 10px;
    }
}
</style></head><body><header>
<nav>
<h1>Meu Portfólio</h1>
<ul>
<li><a href="#sobre">Sobre</a></li>
<li><a href="#projetos">Projetos</a></li>
</ul>
</nav>
</header><section id="sobre">
<img src="https://via.placeholder.com/120" alt="Foto">
<h2>Francisco das Chagas</h2>
<p>Professor e desenvolvedor em formação apaixonado por tecnologia e educação.</p>
</section><section id="projetos">
<h2>Meus Projetos</h2>
<div class="grid" id="projetos-container"></div>
</section><footer>
<p>© 2026 - Portfólio Profissional</p>
</footer><script>
const projetos = [
    {
        nome: "Calculadora JS",
        descricao: "Calculadora funcional feita com JavaScript.",
    },
    {
        nome: "Site Responsivo",
        descricao: "Layout adaptado para celular e desktop.",
    },
    {
        nome: "Jogo da Velha",
        descricao: "Jogo interativo com lógica JS.",
    }
];

const container = document.getElementById("projetos-container");

projetos.forEach(p => {
    const card = document.createElement("div");
    card.classList.add("card");

    card.innerHTML = `
        <h3>${p.nome}</h3>
        <p>${p.descricao}</p>
        <button onclick="alert('Projeto em desenvolvimento')">Ver mais</button>
    `;

    container.appendChild(card);
});
</script></body>
</html>
