# PopLavanderia

Site de uma rede de lavanderias autosserviço em Curitiba, para quem quer lavar, secar e acompanhar o ciclo pelo celular.

🌐 **Site:** [https://pop-lavanderia.vercel.app/](https://pop-lavanderia.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/PopLavanderia](https://github.com/JorgeRamalho/PopLavanderia)

## Sobre

A PopLavanderia apresenta a rede, as oito unidades da cidade e um aplicativo do cliente. A pessoa cria a conta, recarrega créditos e escolhe lavadora ou secadora, acompanhando o tempo e a fase de cada ciclo. O site junta a vitrine da loja (unidades, serviços e um espaço para esperar) com o uso da máquina. Cadastro, saldo e ciclos ficam salvos no navegador.

## Funcionalidades

- Página inicial com carrossel, apresentação das unidades e formulário de cadastro em quatro etapas
- Validação de CPF, telefone, CEP, maioridade e senha, com 20 créditos de boas-vindas ao criar a conta
- Entrada, recuperação e redefinição de senha, com a sessão guardada no navegador
- Aplicativo para escolher a unidade, filtrar máquinas livres e iniciar lavagem ou secagem com o saldo em créditos
- Lavagem Eco (8 kg, 32 min), Plus (12 kg, 38 min) e Max (18 kg, 45 min), com molho, lavagem, enxágue e centrifugação
- Secagem de 20, 35 ou 50 minutos, com opção de mais 10 minutos
- Recarga de créditos no navegador (1 real = 1 crédito), nos pacotes Start, Pop e Família, por PIX ou cartão, e histórico de ciclos e da carteira
- Unidades de Batel, Água Verde, Centro Cívico, Ecoville, Santa Felicidade, Portão, Bigorrilho e Cabral, com endereço, horário e comodidades
- Página da conta para consultar e atualizar os dados cadastrais

## Tecnologias

- HTML, CSS e JavaScript
- Vite, para o servidor de desenvolvimento e a geração do site
- Node.js, para instalar as dependências e rodar os scripts
- Playwright e axe-core, para os testes de interface

## Como executar

```bash
git clone https://github.com/JorgeRamalho/PopLavanderia.git
cd PopLavanderia
npm install
npm run dev
```

O site abre em `http://localhost:5173`.

Para gerar a pasta de publicação, use `npm run build`. Os testes de interface rodam com `npm test`.

## Estrutura do projeto

A organização completa está em [docs/estrutura.md](docs/estrutura.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página inicial |
| `pages/` | Unidades, serviços, acesso, aplicativo e conta |
| `src/` | Estilos, comportamento das páginas, créditos e dados das lojas |
| `public/` | Imagens, favicon, robots e sitemap |
| `docs/` | Documentação da estrutura do repositório |
| `tests/` | Testes de interface |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
