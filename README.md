# Sistemas em uso: apresentação

Cinco sistemas que eu fiz para problemas reais: um para a empresa onde trabalho, um para a catequese da paróquia, um para um consultório e dois para uso em casa. Aqui você vê cada um funcionando, com o problema que resolve, prints e um vídeo de menos de 1 minuto.

| Sistema | Para quem | Vídeo |
|---|---|---|
| [Hub ProAventura](#hub-proaventura) | equipe de uma loja de câmeras e drones | [43 s](videos/hub.mp4) |
| [Chamada da Crisma](#chamada-da-crisma) | catequistas que acompanham 102 jovens | [43 s](videos/crisma.mp4) |
| [Financeiro Familiar](#financeiro-familiar) | uma família que divide as contas da casa | [41 s](videos/financeiro.mp4) |
| [AP Consultório](#ap-consultório) | uma psicóloga | [31 s](videos/consultorio.mp4) |
| [Rango de Casa](#rango-de-casa) | uma casa em que cada um come num horário | [49 s](videos/rango.mp4) |

> **Tudo o que aparece aqui é fictício:** pessoas, telefones, valores, pedidos e documentos foram inventados para a gravação. As telas são dos sistemas de verdade, rodando em ambiente local, sem acesso a dados de produção. O código é privado porque os sistemas guardam dados de clientes, pacientes, menores de idade e família.

**Como eu trabalho:** levanto o problema com quem vai usar, defino o que precisa funcionar e desenvolvo com agentes de IA. O Claude Code implementa, o Codex revisa, e eu confiro cada alteração e autorizo o que vai para o ar.

---

## Hub ProAventura

**O problema.** Assistência técnica e contato com o cliente antes e depois da entrega eram controlados em planilhas separadas. Cotação para revendedor era um PDF montado à mão, e levava mais de 1 hora.

**O que o sistema faz**

- **Assistência técnica:** cada ordem tem uma etapa. Com a avaliação e o orçamento preenchidos, a ordem de serviço sai pronta.
- **Pré e pós-venda:** os pedidos entram da loja virtual e viram uma fila com quem precisa de contato hoje.
- **Catálogo B2B:** o revendedor monta a cotação sozinho, e a equipe recebe a proposta pronta para conferir.
- **Relatórios do mês**, sem montar planilha.

**O resultado.** A cotação caiu de **mais de 1 hora para 10 a 15 minutos**, e a assistência e o pré e pós-venda saíram das planilhas.

[![Prévia: do orçamento à ordem de serviço](imagens/previa-hub.gif)](videos/hub.mp4)

https://github.com/user-attachments/assets/12425e26-c12e-4ac8-a0d8-22cf42ebe63d

![Início do Hub, com o que está parado em cada setor](imagens/hub-inicio.png)

| Ordem de serviço gerada | Relatório do mês |
|---|---|
| ![Ordem de serviço](imagens/hub-ordem-de-servico.png) | ![Relatório de pré e pós-venda](imagens/hub-relatorio.png) |

**Por dentro:** JavaScript, Cloudflare Workers e banco SQL (D1), sem custo de infraestrutura. Cada rota confere sessão e permissão no servidor. 98 testes automatizados.

**Situação:** em uso pela equipe (Assistência, Pré e Pós e Catálogo). O módulo de Estoque está publicado, mas ainda sem dados.

---

## Chamada da Crisma

**O problema.** A presença dos jovens nos encontros e nas missas ficava numa planilha, e cada chamada levava de 10 a 15 minutos.

**O que o sistema faz**

- **Chamada no celular:** o catequista marca só quem faltou, e o resto entra como presente de uma vez.
- **Faltas:** o app conta por jovem, separa encontro de missa e avisa quem chegou ao limite.
- **Falta justificada** não entra na conta, e sábado sem encontro também não.
- **Coordenação:** os cinco grupos na mesma tela, com o que ainda falta marcar.

**O resultado.** A chamada caiu de **10 a 15 minutos para 2 minutos**, com 102 jovens em 5 grupos no sistema.

[![Prévia: a chamada de um grupo](imagens/previa-crisma.gif)](videos/crisma.mp4)

https://github.com/user-attachments/assets/49e68bdc-7f5b-4633-b379-af00d0a2383a

| Grupos | Chamada | Faltas | Coordenação |
|---|---|---|---|
| ![Escolha do grupo](imagens/crisma-grupos.png) | ![Chamada de um grupo](imagens/crisma-chamada.png) | ![Jovens com alerta de faltas](imagens/crisma-faltas.png) | ![Visão da coordenação](imagens/crisma-coordenacao.png) |

**Por dentro:** React, JavaScript, Cloudflare e banco SQL (D1), sem custo de infraestrutura. Cada catequista entra com nome e PIN, a permissão é conferida no servidor e toda alteração fica registrada. 55 testes automatizados.

**Situação:** em uso desde outubro de 2026.

---

## Financeiro Familiar

**O problema.** Saber como estavam as contas da casa custava cerca de 1 hora passando gastos para uma planilha. E o saldo do banco não avisa que vai faltar dinheiro no dia 25.

**O que o sistema faz**

- **Previsão dia a dia:** mostra o dia mais apertado do mês e quanto ainda dá para gastar.
- **Lê o extrato do banco** e liga cada pagamento à conta certa. O que não reconhece, pergunta.
- **Fixos e variáveis:** quanto precisa estar guardado até a próxima entrada.
- **Capi, a assistente:** entende pedidos por texto e mostra o antes e o depois. Só grava com um "Sim", e dá para desfazer.

**O resultado.** O lançamento manual de cerca de **1 hora virou automático**.

[![Prévia: a Capi muda o vencimento de uma conta e desfaz](imagens/previa-financeiro.gif)](videos/financeiro.mp4)

https://github.com/user-attachments/assets/84d5cb4a-4f25-46dc-8d8c-1d8728031013

![Tela Hoje, com a previsão até o fim do mês](imagens/financeiro-hoje.png)

| Fluxo de caixa | No celular |
|---|---|
| ![Fluxo de caixa](imagens/financeiro-fluxo.png) | <img src="imagens/financeiro-celular.png" width="260" alt="Tela Hoje no celular"> |

**Por dentro:** TypeScript, Next.js e PostgreSQL. Toda mudança passa pelo mesmo caminho: mostrar, confirmar, gravar, poder desfazer. 165 testes automatizados.

**Situação:** a família usa a primeira versão. As telas daqui são da segunda, que reconstruí do zero com o que aprendi e que vai substituir a atual. Na gravação, a Capi é a versão de demonstração, que entende pedidos simples sem IA; a que a família usa funciona com IA.

---

## AP Consultório

**O problema.** A psicóloga se perdia na agenda e levava cerca de 30 minutos para chamar os pacientes da semana, um por um.

**O que o sistema faz**

- **Agenda em página de caderno:** marcar uma sessão já cria a cobrança e o lembrete.
- **Lembretes:** a mensagem do WhatsApp sai pronta, com nome, dia e hora. Quem envia é ela.
- **Fechamento do mês:** separa quem já tem os dados para a nota fiscal de quem não tem.

**O resultado.** Chamar os pacientes caiu de **cerca de 30 minutos para 2 minutos**.

[![Prévia: marcar uma sessão](imagens/previa-consultorio.gif)](videos/consultorio.mp4)

https://github.com/user-attachments/assets/ca4419e4-7e1a-43fe-a328-dc2c20a64791

![Início do consultório, com as sessões do dia](imagens/consultorio-inicio.png)

| Pagamentos e fechamento | No celular |
|---|---|
| ![Financeiro do consultório](imagens/consultorio-financeiro.png) | <img src="imagens/consultorio-celular.png" width="260" alt="Início no celular"> |

**Por dentro:** React, TypeScript e PostgreSQL (Supabase), instalável no celular. É o banco, e não a tela, que decide quem lê cada registro.

**Situação:** em uso.

---

## Rango de Casa

**O problema.** Numa casa com horários diferentes, ninguém sabe quantos pratos fazer, quem leva marmita nem o que acabou na despensa.

**O que o sistema faz**

- **Hoje:** cada um marca se come em casa, leva marmita ou come fora, e o número de pratos se ajusta.
- **Lista do mercado:** cada item cai sozinho no setor certo.
- **Cardápio da semana**, à vista de todos.
- **Retrospectiva:** no domingo, a Panelinha, mascote 3D do app, conta como foi a semana.

[![Prévia: a retrospectiva da semana](imagens/previa-rango.gif)](videos/rango.mp4)

https://github.com/user-attachments/assets/ce7a3f93-f093-48a8-815a-a5740bfc7c5f

| Hoje | Compras | Cardápio | Retrospectiva |
|---|---|---|---|
| ![Hoje](imagens/rango-hoje.png) | ![Lista do mercado](imagens/rango-compras.png) | ![Cardápio](imagens/rango-cardapio.png) | ![Retrospectiva](imagens/rango-retrospectiva.png) |

**Por dentro:** React, TypeScript, Cloudflare Workers e banco SQL (D1). A mascote foi modelada no Blender e roda como vídeo com transparência, para não travar no celular.

**Situação:** em uso desde dezembro de 2026.

---

## Contato

Danilo Portilho, estudante de Engenharia da Computação no UNISAL, em Campinas (SP). Procuro estágio em IA aplicada, automação, dados, produto ou QA.

[GitHub](https://github.com/daniloptoledo) · [LinkedIn](https://linkedin.com/in/daniloportilho)
