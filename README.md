# VertoMaker CRM

Sistema de gestão para a operação de impressão 3D **Vertomaker**: tarefas, clientes, estoque, financeiro, orçamentos e ferramentas para quem imprime. É um PWA de arquivo único (`index.html`), sem framework e sem servidor, com todos os dados salvos no navegador.

## Como funciona

- **App:** `index.html` (interface, dados e ferramentas num só arquivo), `sw.js` (cache offline, rede primeiro), `manifest.webmanifest` e ícones.
- **Dados:** `localStorage`, chave `vtm_db`. Backup e restauração por JSON em Configurações.
- **Módulos separados:** `creator/` (Criador 3D, aberto por iframe) e `nfc.html` (Tags NFC).
- **Publicação:** GitHub Pages.

## Módulos

| Área | Módulos |
|---|---|
| Gestão | Painel de Controle, Tarefas, Clientes (funil Kanban), Estatísticas, Calendário, Estoque, Financeiro |
| Orçamentos | Gerador de Orçamento, Histórico de Orçamentos |
| Ferramentas | Calculadora 3D, Criador 3D, Catálogo de Peças, Misturador de Cores, VertoColor Lab, Prompts Bonecos, Links Úteis, Tags NFC, Cortador 3D, Geradores 3D |
| Sistema | Configurações, Atualizações, Instalar App |

### Cortador 3D

Divide modelos STL/OBJ no próprio navegador, sem enviar arquivos para nenhum servidor.

- Importação com limpeza da malha (solda tolerante, normais invertidas, aviso de malha aberta)
- Corte por plano ou corte livre por pontos
- Encaixes: pino solto (folga padrão 0,15 mm por lado), degrau com ressalto, chave anti-rotação e eixo da perna
- Peças exportadas com a face de corte para baixo

## Como atualizar o app

1. Substitua `index.html` (e `sw.js`, se mudou).
2. Em `index.html`, adicione a nova versão **no topo** de `VTM_CHANGELOG` (módulo Atualizações).
3. Registre a mesma versão na seção **Histórico de versões** abaixo.

## Histórico de versões

### v1.9.0 — 08/12/2026
- Geradores 3D: área 3D fixa no topo da tela, também no celular (como no Cortador 3D), para ver a peça mudando enquanto mexe nos deslizantes
- Nome sobre a Inicial: tamanho do nome vinculado ao da inicial (ligado por padrão, proporção de 40%, continua editável) e espessura do nome (encaixe e sobressalência) proporcional ao tamanho dele; espessura mínima de 1 mm na placa do nome

### v1.8.0 — 07/12/2026
- Geradores 3D: campos que medem a peça no plano da mesa passam a se chamar "Tamanho" (espessura e profundidade indicam o eixo Z); câmera do 3D também se aproxima quando a peça fica pequena demais

### v1.7.9 — 06/12/2026
- Geradores 3D: câmera do 3D fixa ao ajustar medidas (só afasta se a peça deixar de caber), grade de 10 mm no chão, inicial presa no centro no Nome sobre a Inicial e 3MF sem coordenadas negativas

### v1.7.8 — 06/12/2026
- Nome sobre a Inicial: disposição Separada com o nome levantado (vista para conferir o encaixe) além de lado a lado; bolinhas de cor rápidas em todos os Geradores 3D

### v1.7.7 — 06/12/2026
- Nome sobre a Inicial no estilo do MakerWorld: nome como placa de espessura constante apoiada no encaixe da inicial, estilo da inicial Sólido ou Contorno, disposição Separadas sem virar o nome e medidas padrão maiores

### v1.7.6 — 06/12/2026
- Nome sobre a Inicial: encaixe com profundidade ajustável (com folga) em vez de recorte total, altura do nome acima da inicial ajustável, disposição Montada ou Separadas (nome de cabeça para baixo ao lado) e suavização de borda própria por peça, que corrige o serrilhado

### v1.7.5 — 06/12/2026
- Geradores 3D: controles deslizantes em todos os campos numéricos (com o número ao lado para digitar); Nome sobre a Inicial em duas peças calculado em resolução 4x maior, com bordas lisas e recorte de encaixe sem serrilhado

### v1.7.4 — 06/12/2026
- Nome sobre a Inicial: novo modelo padrão em **duas peças encaixadas** (sem base; o nome atravessa a inicial e encaixa num recorte com folga ajustável), espessuras separadas e furo opcional; fontes Pacifico, Archivo Black, Lobster e Bebas Neue; os modelos com base continuam disponíveis

### v1.7.3 — 05/12/2026
- Nome sobre a Inicial: novo modo **Encaixado** (o nome recorta a inicial e fica rente, na mesma altura; é o padrão) além do Sobreposto; ao deslocar o nome, a peça cresce junto e ele não é mais cortado

### v1.7.2 — 05/12/2026
- Geradores 3D: trocar a cor no seletor não refaz mais o modelo (só pinta as peças na tela), e os campos numéricos esperam um instante antes de recalcular, o que elimina o lag ao arrastar

### v1.7.1 — 05/12/2026
- Correção no Chaveiro com Logo e no Nome sobre a Inicial: a base em volta do furo não é mais cortada reta; o furo fica encostado na ponta do logo, com argola redonda inteira

### v1.7.0 — 05/12/2026
- Geradores 3D: novo **Chaveiro com Logo** (PNG, JPG ou SVG, base no contorno ou lisa, furo em qualquer lado, 2 cores) e novo **Nome sobre a Inicial** (nome sobre letra grande, fontes e cores próprias, 3 camadas); mais fontes no Chaveiro

### v1.6.7 — 05/12/2026
- Geradores 3D: a Litofania foi removida; ficam Chaveiro/Placa, QR Code 3D e Caixa organizadora

### v1.6.6 — 05/12/2026
- Chaveiro/placa com texto: cantos arredondados, furo, contorno nas letras e as próprias letras com bordas lisas (suavização do contorno), no 3D, no STL e no 3MF

### v1.6.5 — 05/12/2026
- Caixa: cantos arredondados da caixa e da tampa deixam de ser escadinha; a malha segue o arco (16 divisões por canto), com volume igual ao teórico e malha fechada

### v1.6.4 — 05/12/2026
- Caixa: os campos de divisórias passam a ser a quantidade de divisórias em X e em Y (0 = caixa sem divisória); na tampa de encaixe, opção para desligar o recorte da aba, que também some sozinho com divisórias baixas

### v1.6.3 — 05/12/2026
- Correção na caixa com tampa de encaixe: a aba da tampa agora tem recortes onde cruza as divisórias, e a tampa fecha com as divisórias na altura total

### v1.6.2 — 05/12/2026
- Geradores 3D: caixa organizadora com tampa de encaixe, deslizante (trilhos) ou dobradiça com pino, tampa colorida ao lado da caixa, recorte para o dedo; malhas sem junções abertas e litofania com superfície suave

### v1.6.1 — 04/12/2026
- Geradores 3D no estilo MakerLab: galeria, visualizador 3D (three.js) com cores por parte, exportação em 3MF colorido, STL único ou por cor, chaveiro com contorno nas letras e modelos prontos

### v1.6.0 — 04/12/2026
- Novo módulo **Geradores 3D** (Ferramentas): litofania a partir de foto, chaveiro/placa com texto ou nome, QR Code em 3D e caixa organizadora com divisórias; exporta STL (texto e QR também em 2 peças para impressão em 2 cores)

### v1.5.4 — 04/12/2026
- Estatísticas: painel "A Receber" (total em aberto por cliente, com botão 💵 para registrar o pagamento ali mesmo) e painel "Mais Vendidos" (top 5 peças por pedidos, com unidades e faturamento)

### v1.5.3 — 04/12/2026
- Conciliar tarefas: cada tarefa vira um card (pedido) no funil, reaproveitando o card antigo do mesmo pedido
- Conciliar finalizadas: reconhece receitas antigas já lançadas (mesmo valor e nome da tarefa) e não duplica

### v1.5.2 — 04/12/2026
- Botão "Conciliar tarefas" em Clientes: cria no funil os clientes das tarefas antigas (Em Produção se houver tarefa aberta, Entregue se só tiver finalizadas) ou vincula ao cliente de mesmo nome

### v1.5.1 — 04/12/2026
- Botão "Conciliar com Financeiro" em Tarefas Finalizadas: cria a receita das tarefas antigas sem lançamento, com lista para conferir antes e usando a data de entrega

### v1.5.0 — 04/12/2026
- Cadastro único na tarefa: o cliente novo entra no funil (Em Produção) e o cliente existente é reaproveitado, com busca por nome
- Pagamentos na tarefa (campo "Já recebi" e botão 💵, total ou parcial); a receita só entra no Financeiro quando o pagamento é registrado
- Editar a tarefa atualiza o cliente do funil; marcar "Vendido" abre a Nova Tarefa já preenchida
- Resumo "A receber" na lista de tarefas; ao excluir a tarefa é possível apagar também os lançamentos
- Tarefas antigas são migradas: finalizadas contam como já recebidas

### v1.4.0 — 26/11/2026
- Cortador 3D: limpeza da malha na importação, corte livre por pontos com encaixes (pino, degrau, chave, eixo da perna) e mensagens de erro mais claras
- Área 3D do Cortador fixa ao rolar o painel
- Calculadora 3D e Orçamento responsivos no celular, com barra fixa de total
- Painel de Controle com dados reais de produção; tarefas com material do estoque e vários materiais
- Módulo Atualizações passou a ser alimentado por uma lista (`VTM_CHANGELOG`)

### v1.3.0 — Out/2026
- Tags NFC, VertoColor Lab e Criador 3D

### v1.2.0 — 13/03/2025
- Lançamento: modais reais, estoque, financeiro, orçamento com texto para WhatsApp, prompts, links, guias e configurações

## Em breve

- Geradores 3D: borracha para limpar logos, letra caixa/luminária, placa de mesa com profissão, porta-retrato e cofre com texto, furo no QR Code e caixas redondas
- Otimizador de Projetos
- Vitrine pública
- Paint
- Cortador: rabo de andorinha deslizante, seleção por pintura, importar 3MF

## Criador 3D

A documentação do editor paramétrico (estrutura de pastas, como criar modelos, cache `?v=` e notas técnicas) fica em [`creator/README.md`](creator/README.md).
