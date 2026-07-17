# Agenda Fácil

Aplicação simples de agendamento de serviços desenvolvida para o desafio DevClub. O sistema possui uma área para clientes criarem agendamentos e uma área administrativa para acompanhamento e gestão dos atendimentos.

## Tecnologias utilizadas

- HTML5
- CSS3 responsivo
- JavaScript puro
- localStorage para persistência local dos dados

## Funcionalidades

- Agendamento com nome, telefone, serviço, profissional, data e horário.
- Consulta de horários disponíveis por data e profissional.
- Bloqueio de horários já ocupados para o profissional selecionado.
- Confirmação visual após criar um agendamento.
- Área administrativa separada da área do cliente e protegida por login.
- Listagem de todos os agendamentos.
- Filtro de agendamentos por data.
- Visualização dos dados dos clientes.
- Alteração de status: Agendado, Confirmado, Concluído e Cancelado.
- Cancelamento e exclusão de agendamentos.
- Interface responsiva para desktop e mobile.

## Ferramentas de IA utilizadas

- OpenCode com modelo GPT-5.5 para apoio na implementação, organização do código, validação dos requisitos e documentação.

## Como executar localmente

Como o projeto é estático, não é necessário instalar dependências.

1. Abra o arquivo `index.html` diretamente no navegador.
2. Opcionalmente, use uma extensão como Live Server no VS Code para executar com servidor local.

Também é possível servir a pasta com qualquer servidor estático, por exemplo:

```bash
npx serve .
```

## Credenciais de acesso administrativo

- E-mail: `admin@agendafacil.com`
- Senha: `admin123`

Observação: como o projeto é estático e não possui backend, o login é uma proteção demonstrativa feita no front-end com sessão salva em `sessionStorage`.

## Persistência dos dados

Os agendamentos são salvos no `localStorage` do navegador. Isso permite manter os dados após atualizar ou fechar a página, sem exigir backend ou banco externo.

## Decisões técnicas

- A stack estática foi escolhida para manter o projeto simples, rápido de avaliar e fácil de publicar em serviços como GitHub Pages, Netlify ou Vercel.
- A separação entre cliente e administração foi feita por seções independentes na mesma SPA, mantendo navegação simples e responsiva.
- Horários cancelados voltam a ficar disponíveis para novos agendamentos, enquanto horários agendados, confirmados ou concluídos permanecem bloqueados para o mesmo profissional.
- A validação básica acontece no front-end antes de salvar o agendamento, incluindo nome, telefone, serviço, profissional, data futura ou atual e horário disponível.
- O acesso administrativo usa credenciais fixas no front-end por ser uma aplicação estática de demonstração. Em produção, essa regra deveria ficar em um backend com autenticação real.

## Deploy

Para entrega do desafio, publique este projeto em uma plataforma de hospedagem estática e informe o link público no envio.

Sugestões:

- GitHub Pages
- Netlify
- Vercel
